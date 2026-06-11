# Research: sources/bpf-next/drivers/clk/ti/clk-33xx.c

Source group: `group-001193-1f0e753bec12`
Grouped report: `Docs/researches/groups/group-001193-1f0e753bec12_research.md`

## `sources/bpf-next/drivers/clk/ti/clk-33xx.c`
- AM33xx clock init data: defines `omap_clkctrl_reg_data` tables for many CM modules, alias mappings for legacy names, and an init routine that registers clocks, disables autoidle, enables critical clocks, and applies timer/watchdog parent workarounds.
- Important items are the numerous `am3_*_clkctrl_regs` tables, `am3_clkctrl_data`, `am33xx_clks[]`, and `am33xx_dt_clk_init()`; notable special handling is for timer 3/6 parents and switching `wdt1_fck` to the PRCM 32 KHz source.
- Dependencies are TI clkctrl infrastructure plus `dt-bindings/clock/am3.h`; visible risk is largely operational rather than structural: direct `clk_get_sys()` / `clk_set_parent()` calls are assumed to succeed, and boot correctness depends on these hardcoded workarounds.
