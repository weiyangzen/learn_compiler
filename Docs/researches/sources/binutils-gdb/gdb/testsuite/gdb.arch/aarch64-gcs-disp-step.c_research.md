# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/aarch64-gcs-disp-step.c

Source group: `group-000367-ff05732dcf14`
Grouped report: `Docs/researches/groups/group-000367-ff05732dcf14_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/aarch64-gcs-disp-step.c`
Purpose: checks displaced stepping over `bl`/`blr` while GCS is enabled. Important symbols: same GCS feature macros/syscall helpers as above, `function2`, `function_bl`, `function_blr`, and `main`; dependencies are Linux AArch64 GCS plus inline branch instructions. Integration/risk/study: this focuses on keeping guarded and normal call stacks synchronized when GDB emulates displaced instructions; risk is platform specificity and dependence on exact return behavior after branch-and-link.
