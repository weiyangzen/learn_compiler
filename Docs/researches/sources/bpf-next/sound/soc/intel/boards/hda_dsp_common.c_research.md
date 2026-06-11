# Research: sources/bpf-next/sound/soc/intel/boards/hda_dsp_common.c

Source group: `group-004361-e6c79afffce2`
Grouped report: `Docs/researches/groups/group-004361-e6c79afffce2_research.md`

## `sources/bpf-next/sound/soc/intel/boards/hda_dsp_common.c`
- Purpose: Shared HDMI helper for Intel HDA/SOF machine drivers; maps topology FE HDMI PCMs onto HDA codec HDMI converters, then asks the HDA codec driver to expose controls.
- Important symbols/config: `hda_dsp_hdmi_pcm_handle()` scans card runtimes, skipping BE/no-playback links, and matches FE PCMs whose `spcm->id` contains `"HDMI"`; `hda_dsp_hdmi_build_controls()` walks `hcodec->pcm_list_head`, assigns `hpcm->pcm/device`, powers display on/off around `snd_hda_codec_build_controls()`.
- Dependencies/integration: Requires `CONFIG_SND_SOC_SOF_HDA_AUDIO_CODEC`; uses `hdac_hda_priv`, `hda_codec`, `snd_hdac_display_power()`, and is exported under namespace `SND_SOC_INTEL_HDA_DSP_COMMON`.
- Risks/study notes: FE/BE mapping is name/order sensitive: converter index `i` is matched to the Nth FE HDMI PCM found by string scan. If topology naming or ordering changes, mixer control mapping can silently drift. Outside the config guard, no implementation exists.
