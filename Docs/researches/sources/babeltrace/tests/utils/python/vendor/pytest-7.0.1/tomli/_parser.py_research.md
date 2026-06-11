# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/tomli/_parser.py

Source group: `group-000055-6a27cfb067e7`
Grouped report: `Docs/researches/groups/group-000055-6a27cfb067e7_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/tomli/_parser.py`
- Purpose: full TOML parser implementation, producing nested Python dict/list/scalar structures from TOML source.
- Important symbols: `load`/`loads` are public entrypoints; `Flags` enforces TOML namespace mutability rules (`FROZEN`, `EXPLICIT_NEST`); `NestedDict` manages hierarchical container creation; parsing is done by small recursive helpers such as `parse_key`, `parse_value`, `parse_array`, `parse_inline_table`, `parse_basic_str`, and `suffixed_err`.
- Dependencies: standard `string`, `warnings`, typing, `MappingProxyType`; regex/date helpers from `tomli._re`; type aliases from `tomli._types`.
- Integration role: self-contained parser core for TOML config ingestion, including arrays of tables, dotted keys, string escape handling, numeric/date/time parsing, and precise error coordinates.
- Risks/study notes: parsing is mostly hand-written state-machine code over `pos` indices, so correctness depends on careful position updates and immutable/frozen namespace checks; `load()` still accepts text file objects but warns that binary mode is preferred; recursive structures and repeated string concatenation in `parse_basic_str()` are straightforward but could be hotspots on large documents.
