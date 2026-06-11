# Research: sources/bpf-next/drivers/clk/at91/clk-utmi.c

Source group: `group-001092-b211f196d830`
Grouped report: `Docs/researches/groups/group-001092-b211f196d830_research.md`

## `sources/bpf-next/drivers/clk/at91/clk-utmi.c`
Purpose: Fixed-rate 480 MHz UTMI clock support, plus a SAMA7G5-specific mode that only programs crystal-frequency selection. Important symbols are `UTMI_RATE`, `struct clk_utmi`, `clk_utmi_prepare()` with SFR trim programming, `clk_utmi_sama7g5_prepare()`, and the registration helpers `at91_clk_register_utmi()` / `at91_clk_sama7g5_register_utmi()`. Dependencies are `regmap` for PMC and optionally SFR, parent-rate inspection via the common clock framework, and AT91 PMC/SFR register definitions. Integration role is to provide the UTMI/USB high-speed source used directly or via downstream USB clocks in many SoCs. Risks/study notes: supported reference frequencies are hardcoded and narrow, and the legacy prepare path spins until lock with no timeout once enabled.
