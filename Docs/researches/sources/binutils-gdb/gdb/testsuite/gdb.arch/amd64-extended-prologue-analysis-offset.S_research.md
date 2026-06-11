# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-extended-prologue-analysis-offset.S

Source group: `group-000368-90098d1c79c1`
Grouped report: `Docs/researches/groups/group-000368-90098d1c79c1_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-extended-prologue-analysis-offset.S`
Purpose: companion no-CFI extended-prologue testcase built without a frame pointer, so saved-state and locals are `%rsp`-relative. Important symbols: `foo` pushes `r14/r13/r12/rbp/rbx`, allocates 272 bytes, stores the canary at `264(%rsp)`, fills a 256-byte buffer at `(%rsp,%rdx)`, and unwinds via direct `pop`s; `main` is likewise frameless. Dependencies: same CET syntax and stack protector runtime as the previous file. Integration role: stresses GDB’s offset-based prologue analysis when CFA tracking must follow stack-pointer movement rather than `rbp`. Risks/study notes: this is harder than the frame-pointer variant because offsets change across every push/subtract and there is no stable base register.
