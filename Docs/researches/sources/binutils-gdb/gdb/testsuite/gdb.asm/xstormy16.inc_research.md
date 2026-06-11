# Research: sources/binutils-gdb/gdb/testsuite/gdb.asm/xstormy16.inc

Source group: `group-000371-2eec55173e72`
Grouped report: `Docs/researches/groups/group-000371-2eec55173e72_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.asm/xstormy16.inc`
Purpose: xstormy16 macro backend defining basic call/frame/startup sequences. Study note is that `gdbasm_several_nops` is implemented as zero-effect `add` instructions, which matters if the target lacks a canonical `nop`.
