# Research: sources/binutils-gdb/gdb/testsuite/gdb.asm/powerpc64.inc

Source group: `group-000371-2eec55173e72`
Grouped report: `Docs/researches/groups/group-000371-2eec55173e72_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.asm/powerpc64.inc`
Purpose: PowerPC64 big-endian/ELFv1-style macro backend. Important detail is `gdbasm_declare` emitting entries in `.opd` plus a text symbol body; this is ABI-relevant binary tooling, not just syntax sugar.
