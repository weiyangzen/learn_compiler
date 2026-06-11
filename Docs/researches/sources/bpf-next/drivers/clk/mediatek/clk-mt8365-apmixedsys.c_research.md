# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8365-apmixedsys.c

Source group: `group-001111-059e8e29b45a`
Grouped report: `Docs/researches/groups/group-001111-059e8e29b45a_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8365-apmixedsys.c`
- Purpose: MT8365 root PLL provider, including manual export of `univ_en` and `usb20_en` gates in front of the standard PLL registration.
- Key symbols/config: `PLL_B`/`PLL` macros, div tables for ARM/MFG/DSP PLLs, `plls[]`, and custom probe code that first registers two gate HWS from the raw MMIO base.
- Integration/deps/risks: `builtin_platform_driver` makes this core clock infrastructure available early. Manual creation of `CLK_APMIXED_UNIV_EN` and `CLK_APMIXED_USB20_EN` is the ABI-sensitive part because later fixed factors depend on those IDs.
