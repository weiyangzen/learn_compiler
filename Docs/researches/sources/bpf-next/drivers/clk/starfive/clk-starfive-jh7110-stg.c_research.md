# Research: sources/bpf-next/drivers/clk/starfive/clk-starfive-jh7110-stg.c

Source group: `group-001184-0ab927903c09`
Grouped report: `Docs/researches/groups/group-001184-0ab927903c09_research.md`

## `sources/bpf-next/drivers/clk/starfive/clk-starfive-jh7110-stg.c`
- Purpose: JH7110 system-top-group clock/reset controller covering USB, PCIe, security, matrix, E24, and DMA1P-related clocks.
- Important symbols/configuration: `jh7110_stgclk_data[]` contains mostly gates plus a few dividers/muxes; probe is standard generic JH71x0 table registration followed by `rst-stg` auxiliary reset registration.
- Dependencies/integration: many parents are imported from SYSCRG or other top-level clocks by firmware names.
- Risks/study notes: several clocks are marked `CLK_IS_CRITICAL` to preserve interconnect liveness; naming arrays for external parents are positional, so index drift would be dangerous.
