# Research: sources/bpf-next/drivers/staging/greybus/audio_topology.c

Source group: `group-003316-e070d19f23f8`
Grouped report: `Docs/researches/groups/group-003316-e070d19f23f8_research.md`

## `sources/bpf-next/drivers/staging/greybus/audio_topology.c`
- Purpose: parser and runtime control glue for Greybus-provided audio topology blobs, translating them into ALSA controls, widgets, and routes.
- Important symbols: `gbaudio_tplg_parse_data()`, `gbaudio_tplg_release()`, `find_gb_module()`, control/widget ID-name mapping helpers, DAPM event handler `gbaudio_widget_event()`, mixer/enum get/put callbacks.
- Dependencies/integration: consumes `struct gb_audio_topology` and related wire structs from Greybus headers, registers generated controls/widgets with ALSA, and calls `gb_audio_gb_*` plus `gbaudio_module_update()` during DAPM power changes.
- Risks: offset arithmetic (`control_offset`, `widget_offset`, `route_offset`) trusts remote-reported sizes with little visible bounds checking, so malformed topology data is a major parser risk. The parser rewrites names in-place to prefix `"GB %d "`, making mutability and fixed buffer sizes part of the contract. Several lookups depend on parsing those prefixed names back with `sscanf()`.
- Study notes: DAPM widgets `AIF_IN`/`AIF_OUT` are the bridge from module topology into stream setup; route controls can map either plain controls or per-widget controls via separate lists.
