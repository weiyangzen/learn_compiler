# Research: sources/bpf-next/drivers/clk/mediatek/clk-apmixed.c

Source group: `group-001107-f3fda6fc1c92`
Grouped report: `Docs/researches/groups/group-001107-f3fda6fc1c92_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-apmixed.c`
Implements one specialized clock type, `mtk_ref2usb_tx`, as a `clk_hw` wrapper over a single MMIO register controlling `REF2USB_TX_EN/LPF_EN/OUT_EN`. Key symbols are `mtk_clk_register_ref2usb_tx()` and `mtk_ref2usb_tx_ops`; it depends on CCF registration and raw `readl/writel`, and the main study point is the fixed enable sequence with `udelay(100)`, which is timing-sensitive and not abstracted through regmap or reset helpers.
