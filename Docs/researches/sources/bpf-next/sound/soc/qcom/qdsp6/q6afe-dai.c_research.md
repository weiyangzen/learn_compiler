# Research: sources/bpf-next/sound/soc/qcom/qdsp6/q6afe-dai.c

Source group: `group-004377-3d05bce05a82`
Grouped report: `Docs/researches/groups/group-004377-3d05bce05a82_research.md`

## `sources/bpf-next/sound/soc/qcom/qdsp6/q6afe-dai.c`
- Purpose: Q6AFE DAI driver exposing many DSP AFE ports (HDMI, Slimbus, MI2S, TDM, codec DMA, USB) to ALSA SoC, plus DAPM topology wiring.
- Important symbols:
  - `q6afe_dai_data` holds per-port `q6afe_port *`, config unions, start state, and parsed DT private data.
  - Format/config ops: `q6slim_hw_params`, `q6hdmi_hw_params`, `q6i2s_hw_params/set_fmt`, `q6tdm_*`, `q6dma_*`, `q6afe_mi2s_set_sysclk`.
  - Lifecycle: `q6afe_dai_prepare()` configures a DSP port by DAI ID family, starts it, and marks it active; `shutdown()` stops it.
- DAPM integration: large static widget/route tables map ALSA stream names to AFE port widgets for playback/capture.
- DT parsing: `of_q6afe_parse_dai_data()` reads per-child `reg` plus MI2S SD-line masks and several TDM-specific properties into `priv[]`.
- Dependencies: Q6AFE/QDSP common helpers, dt-bindings for AFE port IDs, ALSA DAI/component APIs.
- Integration role: this is the front-door ASoC representation of DSP-side AFE ports, feeding config data into `q6afe_port_*` helpers.
- Risks:
  - `q6hdmi_hw_params()` has no default error for unsupported formats and only sets 16/24-bit widths.
  - `q6tdm_set_tdm_slot()` comment says HW supports 1-32 slots, but implementation only accepts 2/4/8/16.
  - `q6afe_mi2s_set_sysclk()` returns success (`0`) for unknown `clk_id`, which can hide misconfiguration.
- Study notes: the DAI ID ranges drive almost every switch; understanding those ranges is more important than reading the long widget/route tables line by line.
