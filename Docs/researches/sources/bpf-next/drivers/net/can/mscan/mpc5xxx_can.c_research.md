# Research: sources/bpf-next/drivers/net/can/mscan/mpc5xxx_can.c

Source group: `group-002357-5457e27aad08`
Grouped report: `Docs/researches/groups/group-002357-5457e27aad08_research.md`

## `sources/bpf-next/drivers/net/can/mscan/mpc5xxx_can.c`
Purpose: platform driver for Freescale MPC5200/MPC5121 MSCAN blocks, handling DT probing, memory/IRQ mapping, architecture-specific clock derivation, registration, and suspend/resume register save/restore. Important symbols are `mpc5xxx_can_data`, the two `*_can_get_clock()` implementations, `mpc5xxx_can_probe()/remove()`, match table entries, and the PM save/restore logic using a static `saved_regs`; dependencies include OF/platform APIs, PPC SoC clock helpers, clk framework, and generic MSCAN registration APIs. Integration role: it is the only visible transport wrapper for the MSCAN core in this subset. Risks: clock-source selection is architecture- and DT-sensitive, suspend state is global/static rather than per-device, and error paths mix old OF APIs with manual cleanup. Study note: distinguish MPC5200’s hand-derived clock math from MPC5121’s clk framework path.
