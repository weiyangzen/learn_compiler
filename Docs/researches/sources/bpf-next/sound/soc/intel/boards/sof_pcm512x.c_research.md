# Research: sources/bpf-next/sound/soc/intel/boards/sof_pcm512x.c

Source group: `group-004361-e6c79afffce2`
Grouped report: `Docs/researches/groups/group-004361-e6c79afffce2_research.md`

## `sources/bpf-next/sound/soc/intel/boards/sof_pcm512x.c`
- Purpose: SOF machine driver for PCM512x boards such as Up/Up2 HifiBerry DAC+ HAT, with optional DMIC and HDMI playback.
- Important symbols/config: `sof_pcm512x_quirk` encodes SSP port, SSP-capture enable, and DMIC enable; `sof_pcm512x_codec_init()` and startup/shutdown toggle PCM512x GPIO registers; manual `sof_card_dai_links_create()` builds codec/DMIC/HDMI links and adapts CPU DAI naming for legacy BYT/CHT vs newer platforms.
- Dependencies/integration: Uses DMI quirk table, `hda_dsp_common` for HDMI controls, and static `sof_card_private` local to this file for HDMI PCM tracking.
- Risks/study notes: Uses global `is_legacy_cpu` and mutates global `sof_audio_card_pcm512x`. HDMI is entirely disabled on BYT/CHT in late probe. `remove()` iterates components to clear a jack pointer even though this file does not visibly create one; that behavior is inherited cleanup rather than local jack logic.
