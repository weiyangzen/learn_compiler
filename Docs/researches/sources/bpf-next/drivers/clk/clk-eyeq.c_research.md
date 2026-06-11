# Research: sources/bpf-next/drivers/clk/clk-eyeq.c

Source group: `group-001095-5a76986eeaf4`
Grouped report: `Docs/researches/groups/group-001095-5a76986eeaf4_research.md`

## `sources/bpf-next/drivers/clk/clk-eyeq.c`
- Purpose: Mobileye EyeQ5/EyeQ6 family PLL/divider/fixed-factor driver for read-only clocks in the shared OLB block, with both early-boot and platform-driver registration paths plus optional auxiliary-device creation.
- Important symbols/config: PLL parsing is centralized in `eqc_pll_parse_registers()` which interprets integer/fractional mode, bypass, lock, and spread-spectrum accuracy; SoC data is fully table-driven via `struct eqc_match_data` / `eqc_early_match_data`; probe builds `clk_hw_onecell_data` and registers fixed-factor/divider descendants from parsed PLLs.
- Dependencies/integration/risk/study notes: depends on `readq()` access to 64-bit PLL register pairs, OF early init (`CLK_OF_DECLARE_DRIVER`), auxiliary bus helpers, and several DT binding header ID spaces. Main risks are split early/late providers with placeholder `ERR_PTR(-EPROBE_DEFER)` cells, read-only assumption for all clocks, and careful factor downshifting to preserve 32-bit fixed-factor storage; this is a good file to study for staged provider design.
