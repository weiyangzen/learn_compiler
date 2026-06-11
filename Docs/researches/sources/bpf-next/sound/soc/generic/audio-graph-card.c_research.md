# Research: sources/bpf-next/sound/soc/generic/audio-graph-card.c

Source group: `group-004355-a1fcb52cf25d`
Grouped report: `Docs/researches/groups/group-004355-a1fcb52cf25d_research.md`

## `sources/bpf-next/sound/soc/generic/audio-graph-card.c`
- Purpose: generic OF-graph-based ASoC machine/card parser that can build normal links or DPCM FE/BE topologies from graph endpoints.
- Important symbols: `graph_outdrv_event()` amplifier GPIO hook, `graph_parse_node()`, `graph_link_init()`, `graph_dai_link_of()` / `_dpcm()`, link-counting helpers, `audio_graph_parse_of()`, and `graph_probe()`.
- Dependencies/integration: heavily depends on `sound/graph_card.h` and “simple-card utils” helpers (`simple_util_*`, `graph_util_*`), DT graph endpoints/ports, optional `pa` GPIO, and `audio-graph-card` / `audio-graph-scu-card` compatibles.
- Risks/study notes: DPCM selection is heuristic unless `force_dpcm` is set: multiple codec endpoints or convert properties trigger FE/BE splitting. The parser reads properties from multiple hierarchy levels (`top`, `ports`, `port`, `endpoint`), so override precedence is important when studying DT behavior.
