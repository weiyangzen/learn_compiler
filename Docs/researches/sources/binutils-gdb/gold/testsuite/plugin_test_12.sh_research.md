# Research: sources/binutils-gdb/gold/testsuite/plugin_test_12.sh

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/plugin_test_12.sh`
Purpose: checks resolution state when an IR symbol is exported dynamically. It expects `_Z3foov: PREVAILING_DEF_IRONLY_EXP` plus normal version/cleanup logs; integration is a focused symbol-resolution regression for export-dynamic behavior. Study note: this relies on plugin resolution enums, not linker map output.
