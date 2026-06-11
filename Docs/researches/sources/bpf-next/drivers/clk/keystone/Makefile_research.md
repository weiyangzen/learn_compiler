# Research: sources/bpf-next/drivers/clk/keystone/Makefile

Source group: `group-001106-5e0fd25eddf2`
Grouped report: `Docs/researches/groups/group-001106-5e0fd25eddf2_research.md`

## `sources/bpf-next/drivers/clk/keystone/Makefile`
- Build mapping for Keystone drivers: legacy `pll.o gate.o`, SCI-backed `sci-clk.o`, and generic syscon-backed `syscon-clk.o`.
- This file marks the implementation split between direct MMIO clock control and firmware-mediated clocks; there is no shared Keystone runtime comparable to Ingenic `cgu.c`.
