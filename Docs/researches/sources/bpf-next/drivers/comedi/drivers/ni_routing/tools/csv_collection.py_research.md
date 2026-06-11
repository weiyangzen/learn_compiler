# Research: sources/bpf-next/drivers/comedi/drivers/ni_routing/tools/csv_collection.py

Source group: `group-001210-5e3b6f1bbdf1`
Grouped report: `Docs/researches/groups/group-001210-5e3b6f1bbdf1_research.md`

## `sources/bpf-next/drivers/comedi/drivers/ni_routing/tools/csv_collection.py`
- Purpose: lightweight loader for a directory of semicolon-delimited CSV sheets into nested dictionaries.
- Important symbols/configuration:
  - `CSVCollection` subclasses `dict`.
  - `delimiter = ';'`, `quotechar = '"'`, `source_column_name = 'Sources / Destinations'`.
  - Constructor filters out commented rows/columns and optionally strips whitespace.
- Behavior:
  - Each file becomes one top-level entry keyed by basename.
  - Each row becomes `source -> {dest: cell_value}`.
  - Empty/comment-only rows and empty destination maps are dropped.
- Dependencies: Python `csv`, `glob`, `os`.
- Integration role: common parser used by both CSV-to-C generators.
- Risks:
  - Comment handling is simplistic: only first-character checks.
  - Duplicate source names in a CSV would be silently overwritten by dict construction.
  - No schema validation beyond presence of the named source column.
- Study notes: this is intentionally minimal; correctness mostly depends on disciplined CSV input.
