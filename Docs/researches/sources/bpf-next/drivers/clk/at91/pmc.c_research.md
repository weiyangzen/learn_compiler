# Research: sources/bpf-next/drivers/clk/at91/pmc.c

Source group: `group-001092-b211f196d830`
Grouped report: `Docs/researches/groups/group-001092-b211f196d830_research.md`

## `sources/bpf-next/drivers/clk/at91/pmc.c`
Purpose: Shared PMC utility layer for provider lookup, `pmc_data` allocation, DT range parsing, and PM suspend/resume registration. Important symbols are `of_at91_get_clk_range()`, `of_clk_hw_pmc_get()`, `pmc_data_allocate()`, and the `CONFIG_PM` syscore hooks that call `clk_save_context()` / `clk_restore_context()` when backup-mode suspend is indicated by SECURAM. Dependencies are the common clock framework, `regmap`, OF helpers, and optional securam mapping discovered from DT. Integration role is to back every monolithic SoC PMC setup and provide the indexed clock-provider ABI used with `PMC_TYPE_*`. Risks/study notes: provider lookup only validates type/index bounds and logs a generic error, and PM restore is conditional on both PMC and securam DT nodes being present and available.
