# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt7629-hif.c

Source group: `group-001108-b1ca38f2a5a4`
Grouped report: `Docs/researches/groups/group-001108-b1ca38f2a5a4_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt7629-hif.c`
- Purpose: MT7629 PCIe/SSUSB HIF gate and reset driver.
- Important symbols/config: `ssusb_clks[]` and `pcie_clks[]` resemble MT7622, but parents are renamed to top-derived intermediate clocks such as `to_usb3_mcu`, `from_top_ahb`, and `from_top_axi`.
- Dependencies/integration: `mtk_clk_simple_probe` with descriptors attached per compatible string.
- Risks: Module description says `"MT2701 HIF clocks driver"`, which is visibly inconsistent and could confuse grep-based maintenance or diagnostics.
- Study notes: Compare parent names with `clk-mt7629.c` factors to understand how topckgen exports HIF-specific derived feeds.
