# Research: sources/binutils-gdb/ld/testsuite/ld-vsb/sh1.c

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-vsb/sh1.c`
Primary shared-library source for visibility tests. It combines the baseline shared-library functionality from `ld-shared/sh1.c` with extensive visibility-specific code: definitions or externs for `visibility`, `visibility_var`, hidden/protected asm annotations, weak hidden/protected variants, function-pointer/value accessors, common/weak visibility checks, and optional protected `shared_data/shared_func` helpers. Integration is the core DSO under test for symbol preemption/visibility semantics. Risk/study: macro combinations (`HIDDEN_*`, `PROTECTED_*`, `WEAK_TEST`, `SHARED`) radically change symbol binding expectations, so read comments and preprocessor guards closely.
