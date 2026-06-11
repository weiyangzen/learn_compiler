# Research: sources/bpf-next/arch/mips/math-emu/dp_add.c

Source group: `group-000792-f825c876a8c4`
Grouped report: `Docs/researches/groups/group-000792-f825c876a8c4_research.md`

## `sources/bpf-next/arch/mips/math-emu/dp_add.c`
Purpose: software double-precision addition with IEEE class handling, denormal normalization, guard/round/sticky alignment, and final formatting through `ieee754dp_format()`. It depends on the `ieee754dp.h` macro framework (`COMPXDP`, `FLUSHXDP`, `XDPSRS`, etc.). Study note: NaN/INF/ZERO cases are handled first, then normalized arithmetic begins.
