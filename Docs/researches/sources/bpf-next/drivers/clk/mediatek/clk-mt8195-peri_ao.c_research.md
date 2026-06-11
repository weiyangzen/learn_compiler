# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8195-peri_ao.c

Source group: `group-001110-1d8b29bdfe91`
Grouped report: `Docs/researches/groups/group-001110-1d8b29bdfe91_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8195-peri_ao.c`
Purpose: peripheral always-on gate provider for Ethernet, flash/NFI, USB, and PCIe memory clocks. Important symbols: single gate bank, `peri_ao_clks`, common descriptor. Dependencies/integration: DT compatible `mediatek,mt8195-pericfg_ao`, parents like `top_usb_top_*`, `top_spinfi_bclk`, `mem_466m`. Risks/study notes: more storage-oriented than MT8188 due to `spinfi`/`nfi` gates.
