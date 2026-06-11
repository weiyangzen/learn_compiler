# Research: sources/bpf-next/drivers/clk/mvebu/armada-37xx-xtal.c

Source group: `group-001116-a1819175d503`
Grouped report: `Docs/researches/groups/group-001116-a1819175d503_research.md`

## `sources/bpf-next/drivers/clk/mvebu/armada-37xx-xtal.c`
- Purpose: exposes the Armada 37xx crystal clock as a fixed-rate provider by reading a mode bit from the parent syscon.
- Important symbols: `NB_GPIO1_LATCH`, `XTAL_MODE`; 40 MHz when set, otherwise 25 MHz.
- Dependencies/integration: DT compatible `"marvell,armada-3700-xtal-clock"`; uses optional `clock-output-names[0]`.
- Risks/study notes: remove path only deletes the provider, not the registered fixed-rate clock handle; intended as a singleton boot-time provider.
