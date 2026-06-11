# Research: sources/bpf-next/drivers/comedi/drivers/ni_routing/tools/convert_py_to_csv.py

Source group: `group-001210-5e3b6f1bbdf1`
Grouped report: `Docs/researches/groups/group-001210-5e3b6f1bbdf1_research.md`

## `sources/bpf-next/drivers/comedi/drivers/ni_routing/tools/convert_py_to_csv.py`
- Purpose: exports the Pythonized route tables in `ni_values.py` into CSV files for human editing/review.
- Important symbols/functions:
  - `iter_src_values()` passes through `{src: value}` mappings for route-value tables.
  - `iter_src()` treats each listed source as boolean-present for device-route tables.
  - `create_csv()` pivots `dest -> src` data into CSV rows keyed by source.
  - `to_csv()` writes both `csv/route_values/*.csv` and `csv/device_routes/*.csv`.
- Dependencies: `CSVCollection.source_column_name`, `ni_names.value_to_name`, imported generated `ni_values`.
- Integration role: reverse side of the generation loop, letting checked-in C data become editable spreadsheets.
- Risks:
  - Assumes every numeric signal has a reverse name in `value_to_name`.
  - Device-route export discards richer metadata because those tables are boolean only.
  - Existing CSVs are overwritten without merge logic.
- Study notes: together with `convert_c_to_py.c`, this script enables round-tripping from compiled C initializers back to structured CSV.
