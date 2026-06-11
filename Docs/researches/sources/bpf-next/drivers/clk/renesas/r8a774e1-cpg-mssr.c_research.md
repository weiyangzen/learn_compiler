# Research: sources/bpf-next/drivers/clk/renesas/r8a774e1-cpg-mssr.c

Source group: `group-001163-9f1e2ae7cd7f`
Grouped report: `Docs/researches/groups/group-001163-9f1e2ae7cd7f_research.md`

## `sources/bpf-next/drivers/clk/renesas/r8a774e1-cpg-mssr.c`
- Purpose: Gen3 clock description for `r8a774e1`, structurally close to H3/M3-class parts but with a larger multimedia module list.
- Key symbols/config: full `PLL0-4` topology, exported clocks include `z/z2/zg`, `cr`, SD/RPC/HDMI/CANFD dividers. `r8a774e1_mod_clks[]` adds more display/video modules (`vcplf`, `vdpb`, `vspbc`, `vspbd`, `vspi1`, extra FCP blocks) than the leaner `a1/b1` variants.
- Dependencies: same Gen3 framework and DT binding model as neighboring files.
- Integration role: standard Gen3 init path with prohibited mode-pin rejection and `CLK_EXTALR` as the alternate R clock source.
- Risks/study notes: the dense video/FCP/VSP block list makes module-ID mismatches more likely than in smaller variants. Good comparison target for high-end Gen3 SoCs versus trimmed SKUs.
