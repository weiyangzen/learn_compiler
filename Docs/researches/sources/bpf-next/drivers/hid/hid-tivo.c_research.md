# Research: sources/bpf-next/drivers/hid/hid-tivo.c

Source group: `group-001867-055fb9bb1f49`
Grouped report: `Docs/researches/groups/group-001867-055fb9bb1f49_research.md`

## `sources/bpf-next/drivers/hid/hid-tivo.c`
Purpose: remaps a few nonstandard vendor and consumer usages for TiVo Slide remotes to Linux keycodes that better match user expectations.

Important symbols/configuration: `HID_UP_TIVOVENDOR` defines the private usage page; `tivo_input_mapping()` overrides mappings for TiVo, Live TV, thumbs up/down, Enter, and Info; returns `1` only for handled usages so generic HID mapping still covers the rest.

Dependencies/integration: very small HID input-mapping-only driver; depends on `hid-ids.h` for TiVo device IDs and uses `module_hid_driver()` with no custom probe/remove path.

Risks: mapping table is intentionally narrow and usage-specific; unsupported vendor usages silently fall back to generic HID behavior. Study notes: useful reference for how `input_mapping` can surgically replace default key translation without touching transport or report parsing.
