# Research: sources/bpf-next/drivers/clk/ti/Kconfig

Source group: `group-001193-1f0e753bec12`
Grouped report: `Docs/researches/groups/group-001193-1f0e753bec12_research.md`

## `sources/bpf-next/drivers/clk/ti/Kconfig`
- Adds `COMMON_CLK_TI_ADPLL`, a tristate for the dm814x ADPLL common-clock driver.
- It depends on `ARCH_OMAP2PLUS || COMPILE_TEST` and defaults to `y` on `SOC_TI81XX`, reflecting that ADPLL support is optional even inside the larger TI clock stack.
- Integration note: this symbol is separate from the legacy OMAP clock objects built under `CONFIG_ARCH_OMAP2PLUS`.
