# Research: sources/bpf-next/sound/soc/mediatek/mt8183/mt8183-afe-clk.h

Source group: `group-004365-efda45fa31a3`
Grouped report: `Docs/researches/groups/group-004365-efda45fa31a3_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt8183/mt8183-afe-clk.h`
- Purpose: Public clock-control interface for MT8183 audio code.
- Important symbols/configuration: Defines APLL names (`APLL1_W_NAME`, `APLL2_W_NAME`), APLL IDs, and prototypes for init, global clock enable/disable, APLL enable/disable, APLL selection helpers, and MCK control.
- Dependencies: Forward-declares `struct mtk_base_afe`; consumed by I2S, TDM, and core PCM files.
- Integration role: The stable interface between AFE runtime PM / DAIs and the clock implementation.
- Risks: `mt8183_afe_disable_clock()` is declared returning `int`, but callers mostly treat it as a side-effect API.
- Study notes: The widget-name constants in this header are semantically important because DAPM route callbacks compare source widget names against `"APLL1"`/`"APLL2"`.
