# Research: sources/bpf-next/drivers/clocksource/clksrc_st_lpc.c

Source group: `group-001196-e48083d682e5`
Grouped report: `Docs/researches/groups/group-001196-e48083d682e5_research.md`

## `sources/bpf-next/drivers/clocksource/clksrc_st_lpc.c`
- Purpose/integration: clocksource driver for the ST low-power controller timer, enabled only when DT property `st,lpc-mode` selects clocksource mode.
- Key points/risks/study notes: `ddata`, `st_clksrc_reset()`, and the 32-bit `LPC_LPT_LSB_OFF` read path are the key symbols. It depends on a parent clock, MMIO mapping, and `dt-bindings/mfd/st-lpc.h`; the visible implementation ignores the MSB register for timekeeping and sched_clock.
