# Research: sources/binutils-gdb/gas/testsuite/gas/tic6x/unwind-bad-2.s

Source group: `group-000269-a6c9f2100c62`
Grouped report: `Docs/researches/groups/group-000269-a6c9f2100c62_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/tic6x/unwind-bad-2.s`
Purpose: negative unwind-generation suite for unsupported CFA states, bad personality/layout matches, impossible register restores, unhandled CFI escapes, bad frame-pointer definitions, misalignment, overly complex layouts, and negative frame sizes. It uses small code snippets with targeted `.cfi_*` directives to trigger specific failures. Integration role is assembler-side unwinder rejection coverage; risk is exact diagnostic choice because many failures occur during unwind opcode synthesis rather than parsing.
