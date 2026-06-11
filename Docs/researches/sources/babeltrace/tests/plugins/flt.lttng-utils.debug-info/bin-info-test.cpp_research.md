# Research: sources/babeltrace/tests/plugins/flt.lttng-utils.debug-info/bin-info-test.cpp

Source group: `group-000041-a8e54896d806`
Grouped report: `Docs/researches/groups/group-000041-a8e54896d806_research.md`

## `sources/babeltrace/tests/plugins/flt.lttng-utils.debug-info/bin-info-test.cpp`
- Purpose/key symbols: Native tests for debug-info binary lookup helpers. `TestConfig`, `build_id_to_bin()`, `load_config()`, and `subtest_*()` drive scenarios for ELF-only, bundled DWARF, build-ID DWARF, and debug-link DWARF.
- Dependencies/integration: Exercises `lttng-utils/debug-info/bin-info.hpp`, `bt_fd_cache`, GLib path helpers, and environment-provided architecture-specific addresses/offsets assembled by outer Python tests.
- Risks/study notes: Strongly ABI-sensitive: expected addresses, offsets, CRCs, and build IDs come from prebuilt test assets. It validates both symbol name lookup and source-location recovery, including failure on invalid addresses.
