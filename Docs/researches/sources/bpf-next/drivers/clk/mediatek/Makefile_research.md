# Research: sources/bpf-next/drivers/clk/mediatek/Makefile

Source group: `group-001107-f3fda6fc1c92`
Grouped report: `Docs/researches/groups/group-001107-f3fda6fc1c92_research.md`

## `sources/bpf-next/drivers/clk/mediatek/Makefile`
Kbuild manifest for the MediaTek clock subtree: it maps `CONFIG_COMMON_CLK_*` symbols to core objects (`clk-mtk.o`, `clk-pll.o`, `clk-gate.o`, `clk-apmixed.o`, `clk-cpumux.o`, `clk-mux.o`, `reset.o`, FHCTL objects) and SoC/subsystem leaf drivers. Integration is entirely Kconfig-driven, so study this first to see which files are generic framework pieces versus per-SoC providers; risk is build coverage fragmentation because many IP blocks only compile when their exact `CONFIG_COMMON_CLK_*` option is enabled.
