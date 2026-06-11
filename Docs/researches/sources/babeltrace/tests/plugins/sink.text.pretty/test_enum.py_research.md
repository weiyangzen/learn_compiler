# Research: sources/babeltrace/tests/plugins/sink.text.pretty/test_enum.py

Source group: `group-000041-a8e54896d806`
Grouped report: `Docs/researches/groups/group-000041-a8e54896d806_research.md`

## `sources/babeltrace/tests/plugins/sink.text.pretty/test_enum.py`
- Purpose/key symbols: Validates pretty-printer formatting of enumeration fields, including plain enums, overlapping mappings, negative values, and bit-flag display. `_Src` builds enum field classes from mapping dictionaries supplied through `obj`.
- Dependencies/integration: Uses `sink.text.pretty` with `print-enum-flags=True`, writes output to a temp file, and normalizes token order with `sorted_enum_output()` because mapping insertion order is not semantically important.
- Risks/study notes: This is the clearest spec for enum rendering behavior, including `<unknown>`, multiple labels for same value, and mixed range/bit-flag cases.
