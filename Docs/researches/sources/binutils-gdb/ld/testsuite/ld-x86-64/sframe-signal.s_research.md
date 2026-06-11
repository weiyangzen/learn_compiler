# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/sframe-signal.s

Source group: `group-000507-f31977489f39`
Grouped report: `Docs/researches/groups/group-000507-f31977489f39_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/sframe-signal.s`
Purpose: defines signal-trampoline-like `rest_rt` with `.cfi_signal_frame` and custom CFA expression. Integration role is special-case SFrame encoding for signal frames. Study note: `cfi_escape` contents are the ABI-critical detail.
