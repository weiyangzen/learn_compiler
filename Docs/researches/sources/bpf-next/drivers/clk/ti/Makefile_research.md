# Research: sources/bpf-next/drivers/clk/ti/Makefile

Source group: `group-001193-1f0e753bec12`
Grouped report: `Docs/researches/groups/group-001193-1f0e753bec12_research.md`

## `sources/bpf-next/drivers/clk/ti/Makefile`
- Build orchestration for TI clock drivers: under `CONFIG_ARCH_OMAP2PLUS` it assembles a shared `clk-common` set plus SoC-specific init objects; independently it adds `adpll.o` when `CONFIG_COMMON_CLK_TI_ADPLL` is enabled.
- The file shows the split between the older OMAP/TI clock framework pieces (`clock.h`, clkctrl, DPLL/APLL helpers, SoC init files) and the newer standalone ADPLL common-clock driver.
- Study note: this layout matters because `adpll.c` can build outside full OMAP2PLUS SoC builds, while the other TI clock files are tightly coupled to that stack.
