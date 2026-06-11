# Research: sources/bpf-next/drivers/clk/bcm/clk-bcm63xx-gate.c

Source group: `group-001093-5d887221454e`
Grouped report: `Docs/researches/groups/group-001093-5d887221454e_research.md`

## `sources/bpf-next/drivers/clk/bcm/clk-bcm63xx-gate.c`
Purpose: generic gate-clock provider for many BCM63xx SoCs, driven entirely by per-SoC `(name, bit, flags)` tables. Important symbols: `clk_bcm63xx_table_entry`, `clk_bcm63xx_hw`, the SoC-specific tables (`bcm3368_clocks`, `bcm6318_clocks`, `bcm6318_ubus_clocks`, etc.), and `clk_bcm63xx_probe()/remove()`. Dependencies: DT match data selects the correct table; each clock becomes a big-endian gate on a single MMIO register. Integration/risk/study notes: critical clocks such as MIPS/SDR/arbiter are flagged in the tables; probe pre-fills all slots with `-ENODEV`, so consumers can distinguish missing IDs from registration errors.
