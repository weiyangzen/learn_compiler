# Research: sources/bpf-next/sound/soc/qcom/qdsp6/q6dsp-common.c

Source group: `group-004378-ba17b8ea4a73`
Grouped report: `Docs/researches/groups/group-004378-ba17b8ea4a73_research.md`

## `sources/bpf-next/sound/soc/qcom/qdsp6/q6dsp-common.c`
- Purpose: small helper library for PCM channel mapping and HDMI channel-allocation translation.
- Important symbols/config: `q6dsp_map_channels()` and `q6dsp_get_channel_allocation()`, plus the `PCM_CHANNEL_*` semantic mapping defined in the paired header.
- Dependencies: only generic kernel helpers and the paired header.
- Integration role: reused by both ASM and APM code when building PCM media-format blocks or HDMI configuration.
- Risks: `q6dsp_map_channels()` supports 1,2,3,4,5,6,8 channels but not 7, while `q6dsp_get_channel_allocation()` does support 7-channel HDMI; callers must handle `-EINVAL` explicitly for unsupported layouts.
- Study notes: mappings are hard-coded DSP/HDMI conventions, not negotiated dynamically.
