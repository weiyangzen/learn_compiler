# Research: sources/babeltrace/tests/plugins/flt.lttng-utils.debug-info/dwarf-test.cpp

Source group: `group-000041-a8e54896d806`
Grouped report: `Docs/researches/groups/group-000041-a8e54896d806_research.md`

## `sources/babeltrace/tests/plugins/flt.lttng-utils.debug-info/dwarf-test.cpp`
- Purpose/key symbols: Tests low-level DWARF helpers with and without debug info. Uses `bt_dwarf_cu_*`, `bt_dwarf_die_*`, and libdw’s `dwarf_begin()/dwarf_end()`.
- Dependencies/integration: Reads architecture-specific sample binaries from `DWARF_DATA_DIR`; relies on GLib path construction and raw file descriptors.
- Risks/study notes: Checks both failure on stripped ELF and successful DIE traversal/tag/name extraction on full DWARF. The test is sensitive to the sample binary’s first CU/DIE layout.
