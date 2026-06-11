# Research: sources/bpf-next/sound/soc/generic/simple-card.c

Source group: `group-004356-84d3bc4f8601`
Grouped report: `Docs/researches/groups/group-004356-84d3bc4f8601_research.md`

## `sources/bpf-next/sound/soc/generic/simple-card.c`
- Purpose: classic DT-driven “simple-audio-card” machine driver supporting both ordinary CPU-Codec links and optional DPCM decomposition for topologies with multiple CPUs or conversion requirements.
- Important symbols: `simple_parse_dai()`/`simple_parse_platform()` resolve `sound-dai` phandles; `simple_dai_link_of()` builds normal links; `simple_dai_link_of_dpcm()` builds FE and BE halves with dummy counterparts; `simple_for_each_link()` does the two-phase CPU-first/Codec-second traversal; `simple_parse_of()` handles widgets/routing/pin-switches/card name/additional devices; `simple_probe()` supports both OF and legacy platform-data flows.
- Dependencies: consumes the shared helpers in `simple-card-utils.c`; depends on `simple-audio-card` / `simple-scu-audio-card` DT conventions, ASoC core registration, and optionally platform child population under `simple-audio-card,additional-devs`.
- Integration role: generic board driver for simple ASoC bindings. It converts a compact DT description into fully formed `snd_soc_card` links and registers the card.
- Risks: DPCM auto-selection is heuristic: if the topology has more than two child nodes or any `convert-*` property and the compatible selected `DPCM_SELECTABLE`, the parser splits into FE/BE links. That can surprise readers expecting purely structural parsing.
- Study notes: compare `simple_get_dais_count()` with `simple_parse_of()`. Like graph-card2, this driver first computes counts, allocates once via `simple_util_init_priv()`, then reparses to fill arrays.
