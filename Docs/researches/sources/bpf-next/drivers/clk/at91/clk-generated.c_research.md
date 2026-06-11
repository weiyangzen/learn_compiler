# Research: sources/bpf-next/drivers/clk/at91/clk-generated.c

Source group: `group-001092-b211f196d830`
Grouped report: `Docs/researches/groups/group-001092-b211f196d830_research.md`

## `sources/bpf-next/drivers/clk/at91/clk-generated.c`
Purpose: Generic clock (GCK) implementation backed by PMC PCR registers, with optional ability to retune one designated parent (`chg_pid`). Important symbols are `struct clk_generated`, `clk_generated_set()`, `clk_generated_determine_rate()`, `clk_generated_startup()`, and the exported `at91_clk_register_generated()`. Dependencies are a PCR layout, a shared spinlock, optional `mux_table`, `pmc_pcr_lock`, and common clock helpers like `__clk_determine_rate()`. Integration role is to serve SoCs such as SAMA5D2, SAM9X60, and SAM9X7 where many peripherals also have programmable generated clocks with range limits. Risks/study notes: `.get_parent()` returns raw `parent_id` instead of mapping back through `mux_table`, so non-identity mux tables are a visible hazard; the context logic only preserves enable state, not a full firmware rewrite of parent/divider.
