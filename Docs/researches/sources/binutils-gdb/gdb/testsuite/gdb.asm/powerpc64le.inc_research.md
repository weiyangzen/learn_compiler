# Research: sources/binutils-gdb/gdb/testsuite/gdb.asm/powerpc64le.inc

Source group: `group-000371-2eec55173e72`
Grouped report: `Docs/researches/groups/group-000371-2eec55173e72_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.asm/powerpc64le.inc`
Purpose: PowerPC64LE/ELFv2 macro backend. It drops `.opd`, sets `.abiversion 2`, and uses a simpler direct-function-symbol model; study note is that this file captures ABI differences GDB must respect when resolving code/data.
