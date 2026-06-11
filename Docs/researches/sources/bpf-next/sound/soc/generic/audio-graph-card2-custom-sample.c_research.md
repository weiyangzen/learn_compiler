# Research: sources/bpf-next/sound/soc/generic/audio-graph-card2-custom-sample.c

Source group: `group-004356-84d3bc4f8601`
Grouped report: `Docs/researches/groups/group-004356-84d3bc4f8601_research.md`

## `sources/bpf-next/sound/soc/generic/audio-graph-card2-custom-sample.c`
- Purpose: sample platform driver showing how to wrap `audio-graph-card2` with custom private state, parse hooks, and custom DAI ops without reimplementing the core graph parser.
- Important symbols: `struct custom_priv` embeds `struct simple_util_priv`; `simple_to_custom()` recovers the outer container; `custom_hooks` wires `hook_pre`, `hook_post`, and per-link customizers; `custom_ops` overrides `.startup` while reusing `simple_util_*` helpers.
- Dependencies: built on `sound/graph_card.h` APIs such as `audio_graph2_parse_of()`, `audio_graph2_link_normal/dpcm/c2c()`, `graph_util_card_probe()`, and `simple_util_remove()`. Device binding is `compatible = "audio-graph-card2-custom-sample"`.
- Integration role: `custom_probe()` allocates the composite private object, sets `snd_card.name`, installs custom ops, and hands control to the generic parser. `custom_hook_post()` replaces `card->probe` so jack/init behavior runs through `custom_card_probe()`.
- Risks: this is example code, not feature-complete logic. The sample mutates only `custom_params` and logs hooks; real drivers must ensure hook ordering, link mutation, and card probe overrides stay consistent with generic parser expectations.
- Study notes: use this as the minimal extension template for board-specific graph-card2 behavior; the real work happens in the generic helpers it delegates to.
