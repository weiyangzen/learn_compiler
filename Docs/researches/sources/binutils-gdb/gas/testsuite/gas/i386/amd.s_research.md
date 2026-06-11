# Research: sources/binutils-gdb/gas/testsuite/gas/i386/amd.s

Source group: `group-000228-89884b117da5`
Grouped report: `Docs/researches/groups/group-000228-89884b117da5_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/amd.s`
AMD/3DNow! coverage including `prefetchw`, `femms`, many `pf*` instructions, `syscall/sysret`, `rdtscp`, and one raw `.insn` encoding. This file is valuable because it mixes legacy AMD SIMD, system instructions, and manual opcode construction; the risk surface is operand parsing and nonstandard encoding paths.
