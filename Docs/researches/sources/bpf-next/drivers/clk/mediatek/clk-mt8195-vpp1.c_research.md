# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8195-vpp1.c

Source group: `group-001111-059e8e29b45a`
Grouped report: `Docs/researches/groups/group-001111-059e8e29b45a_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8195-vpp1.c`
- Purpose: MT8195 VPP1 gate driver for the secondary VPP pipeline, including SVPP blocks, merge/split logic, display relays, and HDMI/DGI-related paths.
- Key symbols/config: two gate banks and a single `vpp1_clks[]`; parents are mixed across `top_vpp`, `hdmirx_p`, `in_dgi`, `top_dgi_out`, and `clk26m`.
- Integration/deps/risks: platform-ID registered via `mtk_clk_pdev_probe`. This file is worth studying for cross-domain parentage because some gates are sourced from HDMI/DGI clocks rather than the common `top_vpp` root.
