# Research: sources/bpf-next/drivers/clk/at91/clk-master.c

Source group: `group-001092-b211f196d830`
Grouped report: `Docs/researches/groups/group-001092-b211f196d830_research.md`

## `sources/bpf-next/drivers/clk/at91/clk-master.c`
Purpose: Implements AT91 master clock prescaler/divider clocks for older SoCs and the newer SAMA7G5 master-clock block. Important symbols are `struct clk_master`, the RM9200/SAM9X5 layouts, `clk_master_div_set()`, the notifier/safe-divider machinery around global `master_div`, and the SAMA7G5-specific `AT91_PMC_MCR_V2` operations. Dependencies are `regmap`, spinlocks, common clock rate/parent APIs, and SoC-supplied `clk_master_characteristics`. Integration role is central because `masterck_pres` and `masterck_div` feed almost every system/peripheral clock and are registered by nearly every SoC file. Risks/study notes: the notifier model is global and effectively supports one special changeable divider at a time, and firmware mismatch handling is warning-only after resume/restore.
