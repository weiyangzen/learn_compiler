# Research: sources/bpf-next/sound/soc/intel/boards/hda_dsp_common.h

Source group: `group-004361-e6c79afffce2`
Grouped report: `Docs/researches/groups/group-004361-e6c79afffce2_research.md`

## `sources/bpf-next/sound/soc/intel/boards/hda_dsp_common.h`
- Purpose: Public header for the shared HDMI helper.
- Important symbols/config: Declares `hda_dsp_hdmi_build_controls()` when `CONFIG_SND_SOC_SOF_HDA_AUDIO_CODEC` is enabled; otherwise provides an inline stub returning `-EINVAL`.
- Dependencies/integration: Pulls in HDA codec/i915 and `hdac_hda.h` types so board drivers can include one header regardless of config.
- Risks/study notes: Callers must tolerate `-EINVAL` on builds without HDA audio codec support; many machine drivers explicitly do so via late-probe gating.
