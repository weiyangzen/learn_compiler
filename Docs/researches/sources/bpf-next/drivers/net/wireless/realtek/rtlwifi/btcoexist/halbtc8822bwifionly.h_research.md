# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/btcoexist/halbtc8822bwifionly.h

Source group: `group-002861-3472177a1c37`
Grouped report: `Docs/researches/groups/group-002861-3472177a1c37_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/btcoexist/halbtc8822bwifionly.h`
- Purpose: prototypes for the RTL8822B Wi-Fi-only helper functions.
- Important symbols/configuration: four entrypoints only: initial HW config, scan notify, band-switch notify, and direct antenna switch.
- Dependencies/integration: relies on `struct wifi_only_cfg` from the shared coexist header.
- Risks: none in the header itself; the main concern is whether the generic layer actually calls these functions.
- Study notes: small header; mostly useful as a signpost that a separate wifi-only path exists.
