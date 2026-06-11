# Research: sources/bpf-next/sound/soc/mediatek/mt8188/mt8188-dai-etdm.c

Source group: `group-004368-51eae34d2f80`
Grouped report: `Docs/researches/groups/group-004368-51eae34d2f80_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt8188/mt8188-dai-etdm.c`
- Purpose: implements ETDM input/output and DisplayPort/HDMI-style output DAIs. It covers format/inversion/slave-mode setup, mclk/APLL selection, cowork sync mode between ETDM blocks, HDMI channel muxing, DAPM graphs, and per-port clock-source controls.
- Important symbols: `struct mtk_dai_etdm_priv` is the core per-port state cache; `get_etdm_reg()` maps DAI IDs to register banks; `mtk_dai_etdm_enable_mclk()` programs top mux/div clocks and optional output direction; `mtk_dai_etdm_configure()` plus `_in_configure()`/`_out_configure()` emit hardware register settings; `mt8188_dai_etdm_parse_of()` reads DT properties for multi-pin mode, cowork source, and disabled input channels.
- Dependencies: ALSA DAI/DAPM, regmap, clock helpers from `mt8188-afe-clk.c`, device-tree properties, and shared sample-rate helpers like `mt8188_afe_fs_timing()`.
- Integration role: contributes DAIs for `ETDM1_IN`, `ETDM2_IN`, `ETDM1_OUT`, `ETDM2_OUT`, `ETDM3_OUT`, and `DPTX`; also provides the DAPM link between DL10 and HDMI/DPTX channel muxes, and between ETDM capture pins and UL memifs.
- Risks: `afe_priv->dai_priv[MT8188_AFE_IO_DPTX]` is aliased to the same private object as `ETDM3_OUT`, so state changes on one affect the other by design. `get_etdm_id_by_name("DPTX")` resolves to `ETDM3_OUT`, which is subtle but important when reading DAPM callbacks. `mtk_dai_etdm_enable_mclk()` ignores the result of `mt8188_afe_set_clk_rate()` and always returns success after enabling the divider clock. Cowork-source validation only catches some bad topologies.
- Study notes: APLL choice is rate-based unless a fixed APLL is preselected. Input ports can disable individual stereo pairs using DT-provided channel masks. DPTX/ETDM3 share the same physical register bank but have different DAI identities and some dedicated event handling.
