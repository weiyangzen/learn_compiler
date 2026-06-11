# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/return2.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/return2.c`
Purpose: broad return-value ABI test across scalar integer/floating types and `void`. Important symbols are the per-type globals (`*_returnval`), functions (`*_func`), and union `testval`, whose `ffff` buffer is prefilled to detect truncation/partial-register issues; the float/double cases use explicit non-NaN values to avoid misleading comparisons. Risk/study note: this is strongly ABI-dependent and specifically designed to expose wrong-sized or partially restored returns.
