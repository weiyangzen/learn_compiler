# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-extended-prologue-analysis-no-cfi.S

Source group: `group-000368-90098d1c79c1`
Grouped report: `Docs/researches/groups/group-000368-90098d1c79c1_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-extended-prologue-analysis-no-cfi.S`
Purpose: no-CFI x86-64 fixture for testing extended prologue analysis with a frame pointer. Important symbols: `bar` (simple doubling helper), `foo` (pushes `rbp/r15/r14/r13/r12/rbx`, allocates 280 bytes, fills a 256-byte local buffer, uses stack protector canary at `-56(%rbp)`, then sums `bar` calls), and `main` which computes four related args and calls `foo`. Dependencies: ENDBR64/CET-capable assembler syntax and `__stack_chk_fail@PLT`; there is intentionally no unwind metadata. Integration role: forces GDB to recover frame layout heuristically from code shape alone. Risks/study notes: absence of CFI is the point; prologue inference must survive a long save sequence plus canary handling.
