# Research: sources/bpf-next/drivers/clk/at91/clk-main.c

Source group: `group-001092-b211f196d830`
Grouped report: `Docs/researches/groups/group-001092-b211f196d830_research.md`

## `sources/bpf-next/drivers/clk/at91/clk-main.c`
Purpose: Core implementation for main crystal oscillator, internal RC oscillator, and main clock selector variants (`rm9200_main`, `sam9x5_main`). Important symbols are the four clock structs, MOR/MCFR probing helpers, busy-wait prepare paths, and the registration helpers `at91_clk_register_main_osc()`, `at91_clk_register_main_rc_osc()`, `at91_clk_register_rm9200_main()`, and `at91_clk_register_sam9x5_main()`. Dependencies are `regmap`, delay helpers, PMC register definitions, and parent clock names or `clk_hw` pointers from SoC setup/DT compat code. Integration role is foundational: most other AT91 clock trees start from these clock objects and their parent switching semantics. Risks/study notes: `clk_sam9x5_main_save_context()` calls `clk_main_rc_osc_is_prepared()` on a `clk_sam9x5_main` object, which is an obvious container-type mismatch; several prepare loops spin until ready with no timeout except the explicit frequency probe path.
