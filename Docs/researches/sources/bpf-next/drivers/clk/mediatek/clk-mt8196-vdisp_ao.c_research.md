# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8196-vdisp_ao.c

Source group: `group-001111-059e8e29b45a`
Grouped report: `Docs/researches/groups/group-001111-059e8e29b45a_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8196-vdisp_ao.c`
- Purpose: small MT8196 VDISP AO gate provider for display-AO config, DPC, and an SMI sub-common clock.
- Key symbols/config: one gate bank plus HWV mirror; `CLK_MM_V_SMI_SUB_SOMM0` is marked `CLK_IS_CRITICAL`, while the config/DPC gates use HWV ops.
- Integration/deps/risks: OF + `mtk_clk_pdev_probe`; parent is `disp` throughout. The critical SMI clock suggests this block participates in a systemwide always-on display path.
