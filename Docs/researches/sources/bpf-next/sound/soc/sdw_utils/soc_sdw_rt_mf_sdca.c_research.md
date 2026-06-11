# Research: sources/bpf-next/sound/soc/sdw_utils/soc_sdw_rt_mf_sdca.c

Source group: `group-004384-f0f1c0567b0b`
Grouped report: `Docs/researches/groups/group-004384-f0f1c0567b0b_research.md`

## `sources/bpf-next/sound/soc/sdw_utils/soc_sdw_rt_mf_sdca.c`
Purpose: speaker-route helper for Realtek multifunction SDCA codecs that provide speaker paths on separate DAIs. `codec_routes` maps `"rt712"`, `"rt721"`, and `"rt722"` to small static DAPM route arrays; `asoc_sdw_rt_mf_sdca_spk_rtd_init()` derives the codec name from `dai->name`, resolves the map with `get_codec_route_map()`, and adds routes to the card DAPM context. Integration is simple table-driven DAPM hookup; risk is that unsupported/new codec names fail with `-EINVAL`, so this file must track every routed SDCA speaker codec explicitly.
