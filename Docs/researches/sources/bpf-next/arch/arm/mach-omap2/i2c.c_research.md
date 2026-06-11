# Research: sources/bpf-next/arch/arm/mach-omap2/i2c.c

Source group: `group-000703-4e8c2b48a664`
Grouped report: `Docs/researches/groups/group-000703-4e8c2b48a664_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/i2c.c`
- Purpose: custom I2C soft-reset helper for OMAP families needing a disable-reset-enable sequence.
- Important symbols: `omap_i2c_reset()`, `I2C_EN`, `OMAP2_I2C_CON_OFFSET`, `OMAP4_I2C_CON_OFFSET`.
- Dependencies: SoC family checks, hwmod softreset/register access, reset-done polling.
- Integration role: used as a block-specific reset callback where generic hwmod reset is insufficient.
- Risks: always returns 0 even on timeout; offset selection is family-based rather than derived from hwmod data.
