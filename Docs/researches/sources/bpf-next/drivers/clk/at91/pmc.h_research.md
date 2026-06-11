# Research: sources/bpf-next/drivers/clk/at91/pmc.h

Source group: `group-001092-b211f196d830`
Grouped report: `Docs/researches/groups/group-001092-b211f196d830_research.md`

## `sources/bpf-next/drivers/clk/at91/pmc.h`
Purpose: Central header defining the internal PMC clock-driver ABI. Important symbols are `struct pmc_data`, `struct clk_range`, `struct clk_master_layout`, `struct clk_pll_layout`, `struct clk_pll_characteristics`, `struct clk_programmable_layout`, `struct clk_pcr_layout`, `struct at91_clk_pms`, the `nck()`/`ndck()`/`PMC_INIT_TABLE()` helpers, and all exported registration prototypes. Dependencies are Linux clock, regmap, spinlock, and DT-binding types. Integration role is to make the per-clock implementation files and SoC setup files agree on layout/characteristic structures and provider table sizing. Risks/study notes: `nck()` assumes ID tables are ordered by ascending ID and sized by `last_id + 1`, so sparse or unsorted tables would break array sizing.
