# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8196-topckgen2.c

Source group: `group-001111-059e8e29b45a`
Grouped report: `Docs/researches/groups/group-001111-059e8e29b45a_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8196-topckgen2.c`
- Purpose: secondary MT8196 top clock generator (GP2) for camera, image, display, MDP, VENC/VDEC, DVO/DP, and multimedia-infra roots.
- Key symbols/config: fixed factors from `mainpll2/univpll2/mmpll2/tvdpll*`, many multimedia parent tables, and HWV/fenced muxes keyed to `MM_HWV_CG_30..36`.
- Integration/deps/risks: exported as `mediatek,mt8196-topckgen-gp2`; downstream MT8196 media/display drivers depend on names like `disp`, `mdp`, `vdec`, and `venc`. The unusual rational `92/1473` factors for `tvdpll2_d16` and `tvdpll3_d16` are worth extra scrutiny.
