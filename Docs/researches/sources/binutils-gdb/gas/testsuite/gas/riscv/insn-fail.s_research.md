# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/insn-fail.s

Source group: `group-000263-2d9d01a35b3f`
Grouped report: `Docs/researches/groups/group-000263-2d9d01a35b3f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/insn-fail.s`
Purpose: negative tests for the generic `.insn` directive. It feeds malformed formats, missing commas, illegal sizes, and oversized raw instruction literals to ensure strict syntax and width bounds. Risk is unsafe acceptance of truncated or nonsensical custom-encoding requests.
