# Research: sources/bpf-next/sound/soc/generic/simple-card-utils.c

Source group: `group-004356-84d3bc4f8601`
Grouped report: `Docs/researches/groups/group-004356-84d3bc4f8601_research.md`

## `sources/bpf-next/sound/soc/generic/simple-card-utils.c`
- Purpose: shared utility layer for generic ASoC machine drivers, encapsulating DT parsing, runtime clock/TDM setup, conversion fixups, jack wiring, allocation of link/component arrays, and graph/simple-card helper routines.
- Important symbols: `simple_util_parse_convert()` and `simple_util_is_convert_required()` for `convert-*`; `simple_util_parse_clk()` and startup/shutdown/hw_params paths for sysclk management; `simple_util_parse_tdm_width_map()` and `simple_set_tdm()` for slot-width remapping; `simple_util_init_priv()` for bulk allocation/layout of links, dais, components, and codec confs; `graph_util_parse_dai()` and trigger/direction helpers bridge OF graph endpoints to ASoC DAI components.
- Dependencies: depends on DT/OF graph helpers, clock framework, GPIO/jack APIs, and ASoC core. Exports many symbols used by `simple-card.c` and `audio-graph-card2.c`.
- Integration role: this is the glue that lets lightweight machine drivers focus on topology parsing while reusing consistent buffer, clock, link-name, routing, widget, and jack logic.
- Risks: several behaviors are policy-heavy. Fixed-sysclk validation can reject inconsistent endpoints; `simple_util_init_priv()` assumes correct precomputed counts; DPCM dummy CPU/Codec setup is implicit and easy to misunderstand; clock programming happens both at init and `hw_params`, so sequencing with codec/CPU drivers matters.
- Study notes: `simple_util_init_priv()` is the memory-layout centerpiece. It translates abstract `link_info` counts into the contiguous arrays later indexed by helpers like `simple_priv_to_link()` and `runtime_simple_priv_to_props()`.
