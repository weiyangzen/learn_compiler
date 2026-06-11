# Research: sources/bpf-next/sound/soc/mediatek/mt8186/mt8186-afe-clk.h

Source group: `group-004366-e0cf0edb20ba`
Grouped report: `Docs/researches/groups/group-004366-e0cf0edb20ba_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt8186/mt8186-afe-clk.h`
- Purpose: public clock-control interface and clock ID namespace for the MT8186 audio driver.
- Important symbols: APLL names (`APLL1_W_NAME`, `APLL2_W_NAME`), `MT8186_APLL1/2`, full `CLK_*` enum ending at `CLK_NUM`, and the exported control APIs for core clocks, APLLs, and MCKs.
- Dependencies: consumed by the PCM core and individual DAI blocks; relies on the same enum ordering as `aud_clks[]` in the C file.
- Integration role: defines the stable intra-driver contract for clock operations.
- Risks/study notes: the `CLK_*` enum is order-coupled to both the `aud_clks[]` string table and private `clk[]` storage; changing enum order without updating those arrays breaks lookup silently.
