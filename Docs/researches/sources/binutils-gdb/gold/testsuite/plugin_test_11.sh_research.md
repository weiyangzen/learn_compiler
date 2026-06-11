# Research: sources/binutils-gdb/gold/testsuite/plugin_test_11.sh

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/plugin_test_11.sh`
Purpose: baseline plugin test variant where real object files, not `.syms` filenames, appear in diagnostics. It checks the same categories as test 1 but with `two_file_test_*.o` names; integration is another harness mode for `plugin_test.c`. Risk/study: useful for confirming direct-file claim path vs sidecar path.
