# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/tomli/_parser.py

Source group: `group-000062-f4582e97f925`
Grouped report: `Docs/researches/groups/group-000062-f4582e97f925_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/tomli/_parser.py`
- Purpose: full TOML parser implementation producing nested Python dict/list/scalar structures from TOML text or bytes.
- Important symbols/deps: `load`/`loads` are entrypoints; `Flags` tracks immutable/explicit namespaces; `NestedDict` manages nested table creation; parsing is split across `parse_*`, `create_*_rule`, `skip_*`, `suffixed_err`, and `make_safe_parse_float`; depends on regex helpers in `._re` and types in `._types`.
- Integration/risk/study: parser correctness hinges on TOML namespace state rules (`FROZEN`, `EXPLICIT_NEST`) and position tracking; notable risks are high cyclomatic complexity, many string-slicing edge cases, and subtle inline-table/array immutability semantics.
