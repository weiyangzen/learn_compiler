# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8195-vpp0.c

Source group: `group-001111-059e8e29b45a`
Grouped report: `Docs/researches/groups/group-001111-059e8e29b45a_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8195-vpp0.c`
- Purpose: MT8195 VPP0 clock gates for MDP/VPP processing, system interconnect, SMI/GALS links, and warp-engine interfaces.
- Key symbols/config: three gate banks, plain set/clear ops, and a large `vpp0_clks[]` split into functional clusters; most parents are `top_vpp`, while warp relay/async clocks use `top_wpe_vpp`.
- Integration/deps/risks: platform-ID based driver with `mtk_clk_pdev_probe`. Risks are mostly clock-tree consistency and correct mapping of interconnect-style gates (`GALS`, `SMI_*`) that are easy to misread as purely functional blocks.
