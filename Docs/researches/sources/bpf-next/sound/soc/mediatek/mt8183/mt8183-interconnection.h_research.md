# Research: sources/bpf-next/sound/soc/mediatek/mt8183/mt8183-interconnection.h

Source group: `group-004365-efda45fa31a3`
Grouped report: `Docs/researches/groups/group-004365-efda45fa31a3_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt8183/mt8183-interconnection.h`
- Purpose: Symbolic IDs for MT8183 audio interconnect inputs.
- Important symbols/configuration: Defines small integer selectors like `I_ADDA_UL_CH1`, `I_DL1_CH1`, `I_PCM_1_CAP_CH2`, and `I_I2S2_CH2`.
- Dependencies: Consumed by ADDA, memif, I2S, and PCM DAPM mixer definitions.
- Integration role: Keeps mixer-control declarations readable by replacing raw connection bit positions with stable symbolic names.
- Risks: These numeric IDs are hard ABI between source and register layout; any mismatch with hardware docs or `mt8183-reg.h` would silently misroute audio.
- Study notes: The file is intentionally tiny but central to understanding all `SOC_DAPM_SINGLE_AUTODISABLE(..., AFE_CONN*, <ID>, ...)` wiring.
