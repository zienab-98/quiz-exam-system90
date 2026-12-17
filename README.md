# Quiz Examination System

Streamlit interface for students and instructors.

## Run locally
    pip install -r requirements.txt
    streamlit run app.py

Demo logins (password `pass123`): `student1@example.com`, `ahmed1@example.com`.

## Database
By default a SQLite demo database is created from `sql/seed_data.sql`. For the demo only,
quiz closing dates are moved to the end of 2027 and Student One gets two extra courses.

To use SQL Server: run `sql/migrate_sqlserver.sql` once, then add to Streamlit secrets:

    [database]
    url = "mssql+pymssql://USER:PASSWORD@SERVER:1433/QuizExaminationSystem"

The server must be reachable from the internet. Passwords are stored as plain text,
as in the course data, so do not put real accounts in it.
