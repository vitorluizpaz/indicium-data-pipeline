# Indicium Data Engineering Challenge

This project uses several tools to orchestrate a data pipeline with Meltano and Apache Airflow.

## Project structure
1. **Prerequisites**  
   After installing Python, all tools can be installed in any order except Meltano and pipx; pipx must **necessarily** be installed when Meltano is installed. Installing Meltano without pipx can cause conflicts.
   - [Git](https://git-scm.com/downloads)
   - [Python 3.12.0](https://www.python.org/downloads/release/python-3120/)  
   - [Docker](https://www.docker.com/)  
   - [Pipx](https://pipx.pypa.io/stable/installation/)  
   - [Meltano](https://docs.meltano.com/guide/installation-guide)  
   - [Airflow (pip install apache-airflow)](https://airflow.apache.org/docs/apache-airflow/stable/installation/index.html)


2. **Files needed to run the project**  
   To get started, clone the repository:
   ```bash
   git clone https://github.com/vitorluizpaz/indicium-data-pipeline.git
   ```
3. **Container management with Docker**  
   A `docker-compose` file is provided to manage the `postgres-source` and `postgres-target` containers, both running PostgreSQL database services. From the project root, run:
   ```bash
   docker-compose up -d
   ```

   Now load `postgres-source` with the provided `northwind.sql` file:
   ```bash
   docker cp "./files/northwind.sql" postgres_source:/var/lib/northwind.sql
   ```  
   ```bash
   docker exec -it postgres_source psql -U source_user -d northwind -f /var/lib/northwind.sql
   ```

4. **Install Meltano**  
   From inside the meltano directory, run:
   ```bash
   meltano init .
   ```
   
5. **Create extractors and loaders**  
   - The meltano directory contains a `meltano.yml` file with all the plugins used in the project.
   - **Replace** your `meltano.yml` with the `meltano.yml` file in the `files` directory.  

      **WARNING**: To create the extractors and loaders, we used the templates from the [official Meltano Labs documentation](https://github.com/meltanolabs).  
   - **Extractors**:
      - We created an extractor for the provided CSV file (`tap-csv`).
      - We created extractors for each database table (`tap-postgres` and `tap-postgres-{table}` extractors). **Exception**: empty tables, which cause errors when used with `tap-postgres`.  
         **Note**: A separate extractor per table is needed because `tap-postgres` extracts **all tables** by default. To avoid this, we created specific extractors for each table using the `select` parameter (part of step 1 of the challenge).
      
   - **Loaders**:
      - We created a loader for the provided CSV file (`target-csv`).
      - We created a single loader for the provided tables (`target-db-csv`). The separation was necessary due to the different directory patterns in the files.
      - Now, with the files in CSV format, we created a new extractor (`tap-csv2`) to pass the tables and the CSV file located on the local system (part of step 2 of the challenge).
      - To load the extracted data, we created `target-postgres` (part of step 2).  

6. **Configure the Airflow database**  
   Next, initialize Airflow's database with the command:
   ```bash
   airflow db init
   ```

7. **Configure Meltano with Airflow**  
   The `meltano.yml` file was edited to add Airflow as an orchestrator plugin.  
   Then run the following commands (the terminal must be inside the meltano directory):  
   - Update dependencies
   ```bash
   meltano lock --update --all
   ```
   - Install the plugins
   ```bash
   meltano install
   ```

8. **Configure the DAGs**  
   We will configure Airflow to read the DAGs.  
   From the terminal, go to the dags directory inside `indicium-data-pipeline/meltano/orchestrate/dags` and get the absolute path using `pwd`.
   In the `airflow.cfg` file (usually in `~/airflow`), change the `dags_folder` line to:
   ```
   dags_folder = {ABSOLUTE_PATH_TO_DAGS}
   ```

9. **Run the DAGs**  
   **To run Airflow and execute the DAGs that depend on Meltano, the terminal must be inside the meltano directory in the project.**  
   Now run Airflow with:
   ```
   airflow standalone
   ```
  
   After Airflow starts, trigger the DAGs with the commands below (they run with the current date). If you want to pass another date or a past date, use the command in section 11:
   ```bash
   airflow dags unpause {dag_id}
   ```
   After testing, pause them so they do not keep running:
   ```bash
   airflow dags pause {dag_id}
   ```

10. **Test the pipeline steps**  
   - First, run **pipeline_step1** to verify the first step.
   - Then run **pipeline_step2** to verify the second step.
   - If the DAGs succeeded, the `csv` and `postgres` directories should appear under **indicium-data-pipeline/data**, and a success report for each DAG should appear in the terminal.

11. **Run the complete pipeline**  
    Now you can trigger the `pipeline_full` DAG to run the complete pipeline. I suggest testing with a past date and other dates so the DAGs do not reuse files generated by steps 1 and 2:  

      ```bash
      airflow dags trigger {dag_id} -e {EXECUTION_DATE}
      ```

12. **Export the query**  
    After running the pipeline, run a SQL query to verify it works:
    ```bash
    docker exec -it postgres_target bash
    ```

    ```bash
    psql -U target_user -d targetdb -c "COPY (SELECT o.order_id, od.product_id, od.unit_price, od.quantity, od.discount FROM orders o JOIN order_details od ON o.order_id = od.order_id) TO '/var/lib/postgresql/data/final_file.csv' WITH CSV HEADER"
    ```

    Finally, exit the container and copy the generated file to the local system (use `pwd` inside `indicium-data-pipeline/data/final` to get the **absolute path**):
    ```bash
    docker cp postgres_target:/var/lib/postgresql/data/final_file.csv {ABSOLUTE_PATH}  
    ```  
      **The CSV file showing orders and their details is generated inside the final directory.**

## License

MIT — see [LICENSE](LICENSE).
