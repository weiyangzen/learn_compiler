# Research: sources/bpf-next/sound/soc/fsl/imx-card.c

Source group: `group-004355-a1fcb52cf25d`
Grouped report: `Docs/researches/groups/group-004355-a1fcb52cf25d_research.md`

## `sources/bpf-next/sound/soc/fsl/imx-card.c`
- Purpose: generic i.MX machine driver that parses a DT-described card topology and applies codec-specific clocking/channel/rate constraints for several AKM/CS/WM codecs, including ASRC front-end/back-end cases.
- Important symbols: codec tables (`ak4458_fs_mul`, `ak5558_tdm_fs_mul`, etc.), helpers `format_is_dsd()`, `format_is_tdm()`, `akcodec_get_mclk_rate()`, `imx_aif_hw_params()`, `imx_aif_startup()`, `be_hw_params_fixup()`, and `imx_card_parse_of()/probe()`.
- Dependencies/integration: depends on ASoC graph/simple-card parsing helpers, `fsl_sai.h` for SAI sysclk IDs, DT child nodes named `cpu` / `codec`, optional ASRC properties, and codec DAI names to infer `enum codec_type`.
- Risks/study notes: `plat_data->type` is inferred from string comparisons on codec DAI names, so name drift breaks codec-specific behavior. The code mutates the global `ak4497_fs_mul` table at runtime for certain SAI configurations, which is subtle shared state. Startup uses static constraint structs, so review for concurrency assumptions if multiple links open simultaneously.
