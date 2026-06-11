# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8173-apmixedsys.c

Source group: `group-001109-5d81483a60b6`
Grouped report: `Docs/researches/groups/group-001109-5d81483a60b6_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8173-apmixedsys.c`
Purpose: registers MT8173 PLLs, PLL frequency-hopping metadata, and two special derived clocks (`ref2usb_tx`, `hdmi_ref`). Important symbols/config: `plls[]` describes the SoC PLL set; `pllfhs[]` uses the `FH(...)` macro to map frequency-hopping control blocks and masks; probe does `of_iomap()`, parses the `mediatek,mt8173-fhctl` node, registers PLL/FH pairs with `mtk_clk_register_pllfhs()`, then adds `ref2usb_tx` and a power-of-two `hdmi_ref` divider before publishing the provider. Dependencies/integration: depends on `clk-fhctl.h`, `clk-pllfh.h`, `clk-pll.h`, and other MT8173 clock drivers consuming these PLL names. Risks/study notes: this is a core root-clock provider, so failures ripple widely; it has a full remove path, including explicit `iounmap()` and `ref2usb_tx` unregister.
