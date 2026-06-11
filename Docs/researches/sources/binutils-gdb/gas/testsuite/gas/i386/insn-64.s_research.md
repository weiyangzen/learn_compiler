# Research: sources/binutils-gdb/gas/testsuite/gas/i386/insn-64.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/insn-64.s`
Purpose: 64-bit `.insn` coverage including REX-sensitive operands, APX/EVEX additions, split immediates, and advanced prefix attributes. Important symbols/config: `rex.w`, `%r8`/`%r16`, APX examples (`movrs`, `push2p`, `setzub`, `ccmpf`), local labels for relative branches; integration role: exercises the most modern `.insn` descriptor surface in x86-64 mode; risks/study notes: especially valuable for studying how `.insn` models new APX/EVEX fields without mnemonic support.
