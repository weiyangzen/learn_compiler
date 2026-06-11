# Research: sources/binutils-gdb/gdb/testsuite/gdb.asm/alpha.inc

Source group: `group-000371-2eec55173e72`
Grouped report: `Docs/researches/groups/group-000371-2eec55173e72_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.asm/alpha.inc`
Purpose: Alpha-specific macro backend for the generic assembly-source tests. Key details are `.ent/.end`, GP setup via `ldgp`, frame metadata directives, and a local-only `jsr`-based `gdbasm_call`; study note is that unwind/debug metadata is as important here as the instructions themselves.
