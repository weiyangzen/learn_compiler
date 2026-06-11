# Research: sources/binutils-gdb/gdb/features/i386/x32-core.c

Source group: `group-000303-99bca8a43683`
Grouped report: `Docs/researches/groups/group-000303-99bca8a43683_research.md`

## `sources/binutils-gdb/gdb/features/i386/x32-core.c`
Purpose: generated builder for x32 ABI core state, reusing 64-bit GPR widths but with ABI-distinct typing choices. Important symbols/config: `i386_eflags`, `rax`-`r15`, `rip` typed as `uint64`, `rbp/rsp` typed as `int64`, plus segment and x87 state. Dependencies/integration: distinct target description for the x32 ABI, not interchangeable with ordinary AMD64 despite similar register widths. Risks/study: the typing differences from `64bit-core` are the key clue that this models an ABI variant; verify consumers do not assume `code_ptr/data_ptr` semantics from the normal 64-bit description.
