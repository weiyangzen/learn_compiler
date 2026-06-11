# Research: sources/binutils-gdb/gold/testsuite/justsyms_lib.c

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/justsyms_lib.c`
Purpose: provider image for `justsyms_exec.c`. It defines `exported_data = 0x1000` and `exported_func()`; integration is that a later link places text/data at fixed addresses and another link consumes only the symbol table. Study note: the provider is intentionally trivial so address placement is the variable under test.
