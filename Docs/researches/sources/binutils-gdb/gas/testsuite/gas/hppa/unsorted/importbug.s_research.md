# Research: sources/binutils-gdb/gas/testsuite/gas/hppa/unsorted/importbug.s

Source group: `group-000228-89884b117da5`
Grouped report: `Docs/researches/groups/group-000228-89884b117da5_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/hppa/unsorted/importbug.s`
HPPA procedure test with exported data symbol `foo`, imported code symbol `__main`, and an in-function lowercase `.import foo` directive. It exercises mixed-case directive parsing, symbol attribute propagation, and standard HPPA proc/callinfo prologue/epilogue generation; the main risk is case-sensitivity or late import handling differing from `.IMPORT`.
