# Research: sources/coccinelle/python/coccilib/trac.py

## Purpose
Adds a helper for creating Trac tickets directly from Python-side Coccinelle results.

## Important APIs/Data Structures
Exports one function, `add_ticket(self, dbinfo, summary, desc)`, which inserts a defect row into Trac’s `ticket` table.

## Control Flow
The function opens a PostgreSQL connection with `psycopg2`, computes a UTC timestamp, executes a hard-coded `INSERT INTO ticket ... VALUES ...` statement, and commits.

## Dependencies
Imports `psycopg2`, `date` and `datetime` from `datetime`, and `to_timestamp`/`utc` from `trac.util.datefmt`.

## Integration Points
Can be called from embedded Python scripts or output classes when semantic matches should become Trac issues.

## Risks
The SQL statement is built with string interpolation, so unescaped `summary` or `desc` values can break the query or become an injection vector. The helper also assumes a specific Trac schema and fixed field values.

## Test/Build Signals
Import success requires optional third-party dependencies. Runtime validation would need an integration test against a disposable Trac/PostgreSQL instance.
