# Research: sources/bpf-next/drivers/comedi/drivers/ni_routing/tools/make_blank_csv.py

Source group: `group-001210-5e3b6f1bbdf1`
Grouped report: `Docs/researches/groups/group-001210-5e3b6f1bbdf1_research.md`

## `sources/bpf-next/drivers/comedi/drivers/ni_routing/tools/make_blank_csv.py`
- Purpose: emits a template CSV with every known NI signal as both potential source rows and destination columns.
- Important symbols: `to_csv()`, `CSV_DIR = 'csv'`, `value_to_name` ordering from `ni_names`.
- Dependencies: `CSVCollection.source_column_name`, `ni_names.value_to_name`, standard `csv` and `os`.
- Integration role: bootstraps a new family/device table for manual population.
- Risks: writes a single generic `csv/blank_route_table.csv` and overwrites it; no context-specific pruning.
- Study notes: useful for starting a table, but the resulting matrix is maximal and must be curated down.
