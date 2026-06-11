# Research: sources/binutils-gdb/gdb/testsuite/gdb.ada/import/inc.c

Source group: `group-000367-ff05732dcf14`
Grouped report: `Docs/researches/groups/group-000367-ff05732dcf14_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.ada/import/inc.c`
Purpose: defines imported-side data/functions for a mixed-language import/export test. Important symbols: extern `exported_var`/`exported_func`, local `imported_var = 42`, and `imported_func()` combining both; dependency is a separately linked provider of the exported symbols. Integration/risk/study: validates symbol import and expression evaluation across language boundaries; main risk is unresolved externals if paired objects are not built correctly.
