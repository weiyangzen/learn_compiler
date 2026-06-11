# Research: sources/bpf-next/sound/soc/generic/audio-graph-card2.c

Source group: `group-004356-84d3bc4f8601`
Grouped report: `Docs/researches/groups/group-004356-84d3bc4f8601_research.md`

## `sources/bpf-next/sound/soc/generic/audio-graph-card2.c`
- Purpose: generic ASoC machine driver/parser for DT-described audio graph topologies, covering normal CPU<->Codec links, DPCM FE/BE split graphs, codec-to-codec paths, and multi-CPU/multi-codec fanout.
- Important symbols: `enum graph_type`; `__graph_get_type()`/`graph_get_type()` classify DT links; `graph_parse_node*()` populate `snd_soc_dai_link_component` and `simple_util_dai`; `graph_link_init()` derives `dai_fmt`, trigger order, `mclk-fs`, direction flags, ops/init callbacks; `audio_graph2_link_normal/dpcm/c2c()` build one logical link each; `audio_graph2_parse_of()` is the main entry.
- Dependencies: heavily coupled to `simple-card-utils`/`graph_card` helpers for DAI parsing, TDM/clock parsing, card registration, widget/routing parsing, and DPCM fixups. Uses OF graph traversal and ASoC core structures (`snd_soc_card`, `snd_soc_dai_link`, codec confs, aux devs).
- Integration role: this is the reusable machine-driver backend registered as `audio-graph-card2`; custom drivers can call `audio_graph2_parse_of()` with `graph2_custom_hooks` to alter pre/post parse behavior or link construction.
- Risks: DT interpretation is subtle. Multi-link traversal relies on port numbering and remote-endpoint structure; malformed overlays or inconsistent N:M multi graphs can produce invalid `ch_maps` or link counts. `graph_link_init()` repeatedly overwrites properties from progressively broader nodes, so “last writer wins” semantics matter.
- Study notes: the file is organized in two passes. First pass counts links/components (`graph_count*` + `simple_util_init_priv()`), second pass resolves/links/populates. Understanding this allocation-before-parse pattern is key to reading the generic ASoC card drivers.
