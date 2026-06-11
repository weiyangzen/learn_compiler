# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8196-topckgen.c

Source group: `group-001111-059e8e29b45a`
Grouped report: `Docs/researches/groups/group-001111-059e8e29b45a_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8196-topckgen.c`
- Purpose: primary MT8196 top clock generator, defining fixed factors, major root muxes, fenced/HWV-gated muxes, and audio composites.
- Key symbols/config: extensive register definitions, `top_divs[]`, many parent tables, `top_muxes[]`, and `top_aud_divs[]`; uses `MUX_GATE_FENC*`, `MUX_GATE_HWV_FENC*`, and divider/gate composites for audio outputs.
- Integration/deps/risks: central provider exported by `mtk_clk_simple_probe` and consumed by most other MT8196 clock drivers. This is the main place to trace parent names and fence semantics; fence-status bits, HWV done/set/clr registers, and typo-stable clock names are all critical.
