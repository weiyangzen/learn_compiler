# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-extended-prologue-analysis.S

Source group: `group-000369-ab58681683ce`
Grouped report: `Docs/researches/groups/group-000369-ab58681683ce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-extended-prologue-analysis.S`
Hand-authored compiler output used to pin down an AMD64 prologue shape that mixes frame setup, multiple callee-saved pushes, large stack allocation, stack protector loads from `%fs:40`, and CET `endbr64`. Key symbols are `bar`, `foo`, and `main`; the important ABI metadata is the `.cfi_*` stream around `foo`, especially register-save offsets appearing after the pushes/allocation. Integration role is to test GDB prologue skipping/unwind analysis against real assembly, not source-level intent. Main risk is brittleness to exact codegen conventions, so study the `.cfi_offset` ordering, canary slot `-56(%rbp)`, and the large local byte array layout.
