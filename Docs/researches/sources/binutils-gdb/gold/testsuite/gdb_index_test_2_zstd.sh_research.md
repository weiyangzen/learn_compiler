# Research: sources/binutils-gdb/gold/testsuite/gdb_index_test_2_zstd.sh

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/gdb_index_test_2_zstd.sh`
Purpose: wrapper for a zstd-compressed-debug-info `gdb-index` case. It simply dispatches to `gdb_index_test_comm.sh` with `gdb_index_test_2_zstd.stdout`; risk/study is output-format compatibility in the common checker.
