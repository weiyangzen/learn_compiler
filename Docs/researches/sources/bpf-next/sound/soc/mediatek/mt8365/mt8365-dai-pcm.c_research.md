# Research: sources/bpf-next/sound/soc/mediatek/mt8365/mt8365-dai-pcm.c

Source group: `group-004375-44c70251de79`
Grouped report: `Docs/researches/groups/group-004375-44c70251de79_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt8365/mt8365-dai-pcm.c`
- Purpose: MT8365 PCM1 DAI driver for an external modem-style PCM interface, handling master/slave mode, inversion, frame format, and rate/width programming.
- Important symbols: `struct mt8365_pcm_intf_data` stores negotiated format state; `mt8365_dai_configure_pcm1()` writes `PCM_INTF_CON1`; `mt8365_dai_pcm1_set_fmt()` translates ALSA DAI format flags into driver-local state.
- Dependencies/integration: Relies on MT8365 common/clock helpers and register macros, registers a single `PCM1` DAI plus simple DAPM routes for playback/capture endpoints.
- Risks/study notes: Only `SND_SOC_DAIFMT_I2S` is accepted even though the block is named PCM; support is intentionally narrow. `prepare()` skips reconfiguration if both streams are already active, so shared playback/capture assumptions depend on `symmetric_rate` and `symmetric_sample_bits` being enforced correctly.
