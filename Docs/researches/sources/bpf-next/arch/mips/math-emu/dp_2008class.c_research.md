# Research: sources/bpf-next/arch/mips/math-emu/dp_2008class.c

Source group: `group-000792-f825c876a8c4`
Grouped report: `Docs/researches/groups/group-000792-f825c876a8c4_research.md`

## `sources/bpf-next/arch/mips/math-emu/dp_2008class.c`
Purpose: implements IEEE-754-2008 `CLASS.D`, returning a 10-bit class mask for one double. It decodes sign/class via `EXPLODEXDP` and maps SNAN/QNAN/INF/NORM/DNORM/ZERO to bit positions, logging unexpected classes. Integration role is as a helper for R6 `fclass` emulation.
