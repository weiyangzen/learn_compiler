# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/apx-load1.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/apx-load1.s`
Large x86-64 APX relocation corpus. It defines local `bar`, global `foo`, then `_start` exercises dozens of `@GOTPCREL` memory forms across classic and APX/EVEX/NF instructions, including loads, stores, ternary forms, `imul`, and `pushq`; both local and global symbols are referenced. Integration is linker support for GOTPCREL relocation application across new instruction encodings and operand directions. Risk/study: this is very tooling-relevant because instruction encoding diversity, not semantics, is the actual test target.
