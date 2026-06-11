# Research: sources/bpf-next/sound/soc/soc-core.c

Source group: `group-004385-6798c7e9c0ab`
Grouped report: `Docs/researches/groups/group-004385-6798c7e9c0ab_research.md`

## `sources/bpf-next/sound/soc/soc-core.c`
- Purpose: central ASoC orchestration layer for cards, components, DAIs, PCM runtimes, DT parsing, suspend/resume, debugfs/sysfs, and platform-driver registration for `soc-audio`.
- Important symbols: global `client_mutex`, `component_list`, `unbind_card_list`; runtime/card lifecycle helpers such as `snd_soc_register_card()`, `snd_soc_add_pcm_runtimes()`, `snd_soc_bind_card()`, `soc_cleanup_card_resources()`; matching helpers like `snd_soc_find_dai()`, `snd_soc_get_dlc()`, `snd_soc_dai_name_get()`.
- Configuration/state: module param `pmdown_time` seeds per-runtime delayed powerdown; sysfs groups expose `pmdown_time` and DAPM state only when an `rtd` and codec-backed link exist; debugfs optionally exposes global component/DAI lists and per-card/component DAPM trees.
- Dependencies: tightly coupled to DAPM (`snd_soc_dapm_*`), DAI helpers (`snd_soc_dai_*`), topology/dynamic PCM, device-tree/of-graph parsing, DMI naming, regmap/pinctrl/PM, ALSA core `snd_card_*`/`snd_pcm_*`.
- Integration role: binds machine/card descriptions to registered components/DAIs, constructs `snd_soc_pcm_runtime`, probes components/DAIs in ordered phases, sets DAI formats, creates PCM/compress devices, then registers the ALSA card; on component arrival it can rebind deferred cards from `unbind_card_list`.
- Risks: many flows rely on `client_mutex`/DAPM/card mutex ordering; matching is often “first match wins” for shared names/of_nodes; deferred probing paths are common and correctness depends on component registration timing; channel map auto-compensation only covers simple default shapes; cleanup paths are large and easy to regress.
- Study notes: read around `snd_soc_bind_card()` as the top-level probe pipeline; then `soc_dai_link_sanity_check()`, `snd_soc_add_pcm_runtime()`, `soc_probe_component()`, and DT helpers (`snd_soc_of_get_dlc()`, `snd_soc_daifmt_parse_*`) to understand how links are resolved from firmware into live DAIs.
