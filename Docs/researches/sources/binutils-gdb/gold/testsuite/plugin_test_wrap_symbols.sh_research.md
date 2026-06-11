# Research: sources/binutils-gdb/gold/testsuite/plugin_test_wrap_symbols.sh

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/plugin_test_wrap_symbols.sh`
Purpose: tests the `get_wrap_symbols` plugin interface. It expects the plugin to report `Number of wrap symbols = 2`, then `hello` and `jello`; integration is direct validation of wrap-symbol enumeration. Study note: this is capability discovery, not link correctness.
