# Research: sources/bpf-next/drivers/clk/at91/at91sam9rl.c

Source group: `group-001092-b211f196d830`
Grouped report: `Docs/researches/groups/group-001092-b211f196d830_research.md`

## `sources/bpf-next/drivers/clk/at91/at91sam9rl.c`
Purpose: Older AT91SAM9RL PMC setup with a comparatively small graph: `mainck`, `pllack`, `utmick`, master pres/div, two programmable clocks, system PCKs, and legacy peripheral clocks. Important symbols are `sam9rl_mck_characteristics`, `sam9rl_plla_characteristics`, and the compact `at91sam9rl_systemck[]`/`at91sam9rl_periphck[]` tables. Dependencies are the RM9200-style main/master/programmable layouts and the generic legacy peripheral/system helpers. Integration role is early registration by `CLK_OF_DECLARE`, exporting a provider sized from the last clock IDs via `nck()`. Risks/study notes: there is no `plladiv` stage here, so downstream rate assumptions differ from later SoCs, and cleanup is still partial on setup failure.
