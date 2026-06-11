# Research: sources/bpf-next/drivers/hid/hid-topseed.c

Source group: `group-001867-055fb9bb1f49`
Grouped report: `Docs/researches/groups/group-001867-055fb9bb1f49_research.md`

## `sources/bpf-next/drivers/hid/hid-topseed.c`
Purpose: remaps vendor-page usages on TopSeed/BTC/Chicony remote-control devices to Linux multimedia/color/application keys.

Important symbols/configuration: `ts_input_mapping()` only handles `HID_UP_LOGIVENDOR` usages and maps a fixed set to keys like `KEY_WLAN`, `KEY_MEDIA`, `KEY_RED`, `KEY_BLUE`, etc.; unhandled usages return `0` for fallback mapping.

Dependencies/integration: HID input-mapping-only driver with a broad device table spanning several rebadged remotes.

Risks: only vendor-page codes are customized, so any generic-page oddities are out of scope; sharing a single mapping across several brands assumes identical vendor usage semantics. Study notes: another compact mapping driver, but broader and more vendor-reuse-oriented than `hid-tivo.c`.
