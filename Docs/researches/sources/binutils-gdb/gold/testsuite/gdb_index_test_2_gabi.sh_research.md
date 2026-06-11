# Research: sources/binutils-gdb/gold/testsuite/gdb_index_test_2_gabi.sh

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/gdb_index_test_2_gabi.sh`
Purpose: wrapper for the GABI-flavored `gdb-index` output. It delegates to the shared checker with `gdb_index_test_2_gabi.stdout`; integration is variant selection, not test logic. Risk/study: any behavior difference must come from harness/link flags outside this file.
