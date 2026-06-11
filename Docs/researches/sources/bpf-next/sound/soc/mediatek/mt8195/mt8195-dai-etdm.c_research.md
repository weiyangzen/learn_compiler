# Research: sources/bpf-next/sound/soc/mediatek/mt8195/mt8195-dai-etdm.c

Source group: `group-004373-f45daba91a09`
Grouped report: `Docs/researches/groups/group-004373-f45daba91a09_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt8195/mt8195-dai-etdm.c`
- Purpose: implements ETDM/TDM/I2S-style digital interfaces, including `ETDM1/2 IN`, `ETDM1/2/3 OUT`, and the special `DPTX` playback path sharing `ETDM3_OUT`.
- Important symbols/config:
  - `struct mtk_dai_etdm_priv`: per-port state for master/slave mode, format, inversion, slots, MCLK settings, cowork/sync topology, disabled input channels, and enable refcount.
  - `get_etdm_reg()`, `get_etdm_dir()`, `get_etdm_fs_timing()`: core register/timing translation helpers.
  - `mtk_dai_etdm_parse_of()`: parses DT properties for always-on MCLK, multi-pin mode, cowork source, and per-channel disable maps.
  - `mt8195_etdm_sync_mode_configure()`: programs cowork/slave sync source selection.
  - `mtk_dai_etdm_mclk_configure()`: chooses parent APLL and divider rate for interface MCLK.
  - `mtk_dai_etdm_configure()`, `mtk_dai_etdm_in_configure()`, `mtk_dai_etdm_out_configure()`: main hardware programming path.
  - `mt8195_afe_enable_etdm()` / `mt8195_afe_disable_etdm()`: refcounted EN bit control.
  - DPTX-specific helpers:
    - `mtk_dai_hdmitx_dptx_hw_params()`
    - `mtk_dai_get_dptx_ch_en()`
    - `mtk_dai_get_dptx_wlen()`
  - DAPM: large `I012-I019`, `I072-I095`, `O048-O095`, HDMI/DPTX mux widgets.
- Dependencies:
  - MT8195 clock helpers and top-clock IDs.
  - Core memif namespace from `mt8195-afe-pcm.c` (`DL10`, `UL8`, `UL3`, `I046...`).
  - Device-tree properties on the AFE node.
- Integration role: provides the machine driver’s external digital BE interfaces, speaker/headset codec links, HDMI audio path, and DP audio path. It is the main bridge between internal memifs and external serial audio buses.
- Risks:
  - Cowork mode is complex: one interface can borrow timing from another, and `DPTX` shares private state with `ETDM3_OUT`; state coupling is easy to misread.
  - `ETDM1_OUT` rejects standalone slave mode, so bad machine constraints can fail at runtime.
  - DAI advertises wide rate support, but configuration depends on valid BCK/MCLK divisibility and format constraints.
  - DT-driven channel-disable and cowork-source configuration is not deeply validated beyond basic bounds checks.
- Study notes:
  - First trace `init_etdm_priv_data()` and `mtk_dai_etdm_parse_of()`, then follow `startup` -> `hw_params` -> `trigger`.
  - `DPTX` is not a separate hardware block end-to-end; it reuses `ETDM3_OUT` state and adds `AFE_DPTX_CON` programming.
