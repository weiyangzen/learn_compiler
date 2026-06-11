# Research: sources/bpf-next/drivers/net/wireless/mediatek/Kconfig

Source group: `group-002832-798216692101`
Grouped report: `Docs/researches/groups/group-002832-798216692101_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/Kconfig`
- Purpose: vendor-level Kconfig entry for MediaTek wireless drivers.
- Important symbols/config: `WLAN_VENDOR_MEDIATEK` is a simple visibility gate with default `y`; it sources `mt7601u/Kconfig` and `mt76/Kconfig` when enabled.
- Dependencies/integration/risk/study: this file has no runtime logic; it only controls menu exposure. Integration role is purely build/configuration fan-out. Risk is minimal; the main study note is that answering `N` hides downstream driver questions rather than directly toggling code generation by itself.
