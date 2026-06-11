# Research: sources/binutils-gdb/sim/testsuite/h8300/rotxl.s

Source group: `group-000662-dbbe3d1d868d`
Grouped report: `Docs/researches/groups/group-000662-dbbe3d1d868d_research.md`

## `sources/binutils-gdb/sim/testsuite/h8300/rotxl.s`
This file tests rotate-through-carry left, but only on register operands: byte for all listed CPUs, and word/long only when `sim_cpu` is nonzero. The crucial setup is `set_ccr_zero`, since these instructions differ from plain rotate by consuming and producing carry; the commented `;;; .word` values also make this a compact opcode-reference file. Its integration role is narrower than `rotl.s`, and the main risk is missing memory-form coverage entirely.
