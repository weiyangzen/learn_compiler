# Research: sources/bpf-next/sound/soc/mediatek/mt8195/mt8195-dai-adda.c

Source group: `group-004373-f45daba91a09`
Grouped report: `Docs/researches/groups/group-004373-f45daba91a09_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt8195/mt8195-dai-adda.c`
- Purpose: implements the analog ADDA backends: playback `DL_SRC` and capture `UL_SRC1`/`UL_SRC2`, including MTKAIF setup, mic-type switching, gain control, and hires clock gating.
- Important symbols/config:
  - `struct mtk_dai_adda_priv { bool hires_required; }`: per-DAI runtime state used by DAPM conditional routes.
  - `mt8195_adda_mtkaif_init()`: programs MTKAIF protocol/delay registers using `afe_priv->mtkaif_params`.
  - DAPM event handlers:
    - `mtk_adda_mtkaif_cfg_event()`
    - `mtk_adda_dl_event()`
    - `mtk_adda_ul_event()`
    - `mtk_adda6_ul_event()`
    - `mtk_audio_hires_event()`
  - `mtk_afe_adda_hires_connect()`: conditional route hook that enables hires clock supplies only when `hw_params` marked the stream as hires.
  - Controls:
    - `ADDA_DL_Gain`
    - `MTKAIF_DMIC`
    - `MTKAIF_ADDA6_ONLY`
  - `mtk_dai_da_configure()` / `mtk_dai_ad_configure()`: rate-dependent register programming for playback/capture.
  - `mtk_dai_adda_hw_params()`: sets `hires_required` and applies DA/AD configuration.
- Dependencies:
  - `afe_priv->mtkaif_params`, which are filled by machine-driver calibration logic in `mt8195-mt6359.c`.
  - Clock helpers for switching `AUDIO_HIRES`.
  - Shared ADDA rate helpers from `../common/mtk-dai-adda-common.h`.
- Integration role: BE DAI implementation behind the machine driver’s `DL_SRC_BE`, `UL_SRC1_BE`, and `UL_SRC2_BE`; also injects internal graph nodes `I168-I171` and `O176/O177` that memif routing uses.
- Risks:
  - MTKAIF calibration failure is tolerated and only logged; audio may still run with suboptimal timing.
  - `MTKAIF_DMIC` and `MTKAIF_ADDA6_ONLY` are global mutable flags, so concurrent use of both capture paths depends on shared state.
  - Hires clock routing depends on `hw_params` updating `hires_required` before DAPM path evaluation.
- Study notes:
  - Read alongside `mt8195_mt6359_mtkaif_calibration()` in the machine driver; that explains where `mtkaif_phase_cycle[]` comes from.
  - The `ADDA Enable` / `Playback Enable` / `Capture Enable` supplies are the key DAPM sequencing points.
