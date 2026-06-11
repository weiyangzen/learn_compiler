# Research: sources/bpf-next/sound/soc/meson/axg-card.c

Source group: `group-004375-44c70251de79`
Grouped report: `Docs/researches/groups/group-004375-44c70251de79_research.md`

## `sources/bpf-next/sound/soc/meson/axg-card.c`
- Purpose: AXG/G12A sound-card machine driver that parses DT-defined FE/BE links, especially TDM links with slot masks and optional loopback backends.
- Important symbols: `struct axg_dai_link_tdm_data` carries per-link TDM config; `axg_card_parse_tdm()` populates masks/slot widths and appends loopback links; `axg_card_tdm_dai_init()` programs codec and CPU slot maps.
- Dependencies/integration: Built on generic `meson-card` helpers plus TDM interface helper `axg_tdm_set_tdm_slots()`. Match data hooks into `meson_card_probe`.
- Risks/study notes: Link array is reallocated dynamically to inject loopback links, so index management is delicate. Slot parsing disables playback/capture directions when masks are empty; malformed DT can silently reshape link capabilities before later failure.
