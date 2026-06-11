# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8196-mcu.c

Source group: `group-001111-059e8e29b45a`
Grouped report: `Docs/researches/groups/group-001111-059e8e29b45a_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8196-mcu.c`
- Purpose: MT8196 MCU PLL provider for separate CPU cluster, CCI, and PTP PLL control nodes.
- Key symbols/config: one generic `PLL` macro populates single-entry arrays such as `cpu_bl_plls[]` and `cci_plls[]`; probe hardcodes `num_plls = 1`.
- Integration/deps/risks: OF match data points directly at one `mtk_pll_data` array per compatible, and the driver builds a onecell provider around that single PLL. Correctness depends on each compatible mapping to a distinct MMIO region because all register offsets are identical within the file.
