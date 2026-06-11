# Research: sources/bpf-next/sound/soc/mediatek/mt8188/mt8188-afe-clk.h

Source group: `group-004368-51eae34d2f80`
Grouped report: `Docs/researches/groups/group-004368-51eae34d2f80_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt8188/mt8188-afe-clk.h`
- Purpose: public clock-control header for the MT8188 AFE driver family.
- Important symbols: `APLL1_W_NAME`/`APLL2_W_NAME` provide canonical DAPM widget names; the `MT8188_CLK_*` enum defines the shared clock index space used by `afe_priv->clk`; `MT8188_AUD_PLL*` and `MT8188_MCK_SEL_*` encode APLL and master-clock source selections.
- Dependencies: forward-declares `struct mtk_base_afe`; relies on Linux `struct clk` types in function prototypes.
- Integration role: included by the platform file and DAI implementations so they can share the same clock IDs and helper APIs.
- Risks: the enum ordering is ABI-like within this driver subset because array indexing in `.c` files depends on exact positional alignment. Any insertion or omission must be mirrored in `aud_clks[]` and related tables.
- Study notes: The API surface is intentionally narrow: source/rate queries, clock init, raw clk wrappers, APLL enable/disable, and main/regmap-access clock sequencing.
