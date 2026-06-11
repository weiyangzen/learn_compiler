# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/aarch64-gcs-return.c

Source group: `group-000367-ff05732dcf14`
Grouped report: `Docs/researches/groups/group-000367-ff05732dcf14_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/aarch64-gcs-return.c`
Purpose: exercises GDB’s `return`/frame-manipulation behavior in a GCS-enabled process. Important symbols: GCS enablement helpers, `call2`, `call1`, and `main` with break comments; dependencies are Linux AArch64 shadow-stack support. Integration/risk/study: the interesting state is a small call chain under enforced guarded returns; risk is that behavior meaningfully depends on kernel GCS implementation and debugger support, not the trivial C logic.
