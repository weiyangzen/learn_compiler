# Research: sources/babeltrace/tests/plugins/flt.lttng-utils.debug-info/test_dwarf.py

Source group: `group-000041-a8e54896d806`
Grouped report: `Docs/researches/groups/group-000041-a8e54896d806_research.md`

## `sources/babeltrace/tests/plugins/flt.lttng-utils.debug-info/test_dwarf.py`
- Purpose/key symbols: Parametrized runner for `dwarf-test.bin` across supported architectures.
- Dependencies/integration: Uses `bt_tests_utils` and `DWARF_DATA_DIR` injection to feed the correct sample binary directory into the C++ test executable.
- Risks/study notes: Thin orchestration layer; failures usually indicate either missing built test binaries or drift in the DWARF sample artifacts.
