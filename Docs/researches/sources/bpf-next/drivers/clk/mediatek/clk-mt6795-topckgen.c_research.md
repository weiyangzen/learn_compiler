# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt6795-topckgen.c

Source group: `group-001108-b1ca38f2a5a4`
Grouped report: `Docs/researches/groups/group-001108-b1ca38f2a5a4_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt6795-topckgen.c`
- Purpose: MT6795 top clock generator driver defining the SoC-wide fixed clocks, factor clocks, muxes, and audio dividers.
- Important symbols/config: `fixed_clks[]`, very large `top_divs[]`, `top_muxes[]`, and `top_aud_divs[]`; helper macros `TOP_MUX_GATE`/`TOP_MUX_GATE_NOSR` encode update-register semantics. Critical muxes include `axi_sel`, `mem_sel`, `ddrphycfg_sel`, `cci400_sel`; `dpi0_sel` intentionally avoids rate propagation.
- Dependencies/integration: Delivered as one `mtk_clk_desc` for compatible `"mediatek,mt6795-topckgen"`. Relies on common mux/gate/divider helpers and DT binding IDs.
- Risks: Many factors intentionally model non-physical or product-variable clocks with `DUMMY_RATE`; consumers must not treat all clock rates as meaningful. Parent arrays contain repeated placeholders like `"clk26m"`, so index meaning matters more than names alone.
- Study notes: This is the central topology file for MT6795; other MT6795 domain drivers mostly consume names introduced here.
