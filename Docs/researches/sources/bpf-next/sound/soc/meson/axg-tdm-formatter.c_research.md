# Research: sources/bpf-next/sound/soc/meson/axg-tdm-formatter.c

Source group: `group-004375-44c70251de79`
Grouped report: `Docs/researches/groups/group-004375-44c70251de79_research.md`

## `sources/bpf-next/sound/soc/meson/axg-tdm-formatter.c`
- Purpose: Shared formatter framework for TDM input/output formatter blocks, managing attachment to `axg_tdm_stream`, power-up clock parenting, reset, and enable/disable sequencing.
- Important symbols: `axg_tdm_formatter_set_channel_masks()` distributes active channels across lane slot masks; `axg_tdm_formatter_event()` hooks DAPM power events; `axg_tdm_stream_start/stop/set_cont_clocks()` coordinate all attached formatters per stream.
- Dependencies/integration: Core glue under `axg-tdmin`/`axg-tdmout`; depends on `axg-tdm.h` stream/iface abstractions and a per-device formatter driver descriptor.
- Risks/study notes: The channel-distribution algorithm intentionally mimics hardware lane packing; it is non-obvious and central to channel ordering. Formatter enable path resets hardware on every start to avoid a documented g12a lane-start bug.
