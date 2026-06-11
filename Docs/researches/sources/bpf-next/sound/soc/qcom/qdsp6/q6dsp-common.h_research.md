# Research: sources/bpf-next/sound/soc/qcom/qdsp6/q6dsp-common.h

Source group: `group-004378-ba17b8ea4a73`
Grouped report: `Docs/researches/groups/group-004378-ba17b8ea4a73_research.md`

## `sources/bpf-next/sound/soc/qcom/qdsp6/q6dsp-common.h`
- Purpose: shared channel-count/channel-position definitions and helper prototypes for qdsp6 audio drivers.
- Important symbols/config: `PCM_MAX_NUM_CHANNEL`, `PCM_CHANNEL_*`, `q6dsp_map_channels()`, and `q6dsp_get_channel_allocation()`.
- Dependencies: generic kernel types.
- Integration role: common vocabulary for PCM media-format builders across multiple transport stacks.
- Risks: the same channel constants also appear in other headers (`q6apm.h`), so keeping them aligned matters.
- Study notes: this is the lowest-level shared header in the subset.
