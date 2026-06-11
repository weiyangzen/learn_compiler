# Research: sources/binutils-gdb/ld/testsuite/ld-riscv-elf/weakref64.s

Source group: `group-000504-4e9f4b46e7ad`
Grouped report: `Docs/researches/groups/group-000504-4e9f4b46e7ad_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/weakref64.s`
Purpose: same weak-undefined pattern as `weakref32.s`, but for 64-bit ABI using `sd`/`ld` in the call-preservation path. Integration role: ensures the same weak-symbol relocation semantics hold under LP64 codegen. Study note: diff against the 32-bit file is nearly all ABI width.
