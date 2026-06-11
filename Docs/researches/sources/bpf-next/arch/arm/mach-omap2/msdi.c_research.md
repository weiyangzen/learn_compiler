# Research: sources/bpf-next/arch/arm/mach-omap2/msdi.c

Source group: `group-000703-4e8c2b48a664`
Grouped report: `Docs/researches/groups/group-000703-4e8c2b48a664_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/msdi.c`
- Purpose: custom reset handler for the OMAP2420 MSDI block.
- Important symbols: `omap_msdi_reset()`, `MSDI_CON_OFFSET`, `MSDI_CON_POW_MASK`, `MSDI_CON_CLKD_*`, `MSDI_TARGET_RESET_CLKD`.
- Dependencies: hwmod softreset, hwmod register access, reset polling, `mmc.h`.
- Integration role: encodes undocumented reset prerequisites for the legacy MSDI IP.
- Risks: constant `MSDI_TARGET_RESET_CLKD` is `0x3ff` while mask is 6 bits wide; effect relies on truncation through the register write path. Function still returns 0 on timeout.
- Study notes: reset lowers clock rate intentionally to minimize disturbance to attached cards.
