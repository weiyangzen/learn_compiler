# Research: sources/bpf-next/include/sound/graph_card.h

Source group: `group-003850-cca495d3c5ef`
Grouped report: `Docs/researches/groups/group-003850-cca495d3c5ef_research.md`

## `sources/bpf-next/include/sound/graph_card.h`
- Purpose: public parser hooks for ASoC audio graph card support.
- Important symbols/configuration: `GRAPH2_CUSTOM` callback type; `struct graph2_custom_hooks` with `hook_pre`, `hook_post`, and per-link-type custom handlers; parse/link functions `audio_graph_parse_of()`, `audio_graph2_parse_of()`, `audio_graph2_link_normal()`, `audio_graph2_link_dpcm()`, `audio_graph2_link_c2c()`.
- Dependencies: includes `sound/simple_card_utils.h`; uses OF `struct device_node` and helper types such as `struct simple_util_priv` and `struct link_info`.
- Integration role: lets board/machine drivers extend generic graph parsing for normal, DPCM, or codec-to-codec links.
- Risks: callback ordering and link-type dispatch matter; misuse can silently produce malformed DAI link topology.
- Study notes: treat this as orchestration glue around `simple_card` infrastructure rather than codec/controller logic.
