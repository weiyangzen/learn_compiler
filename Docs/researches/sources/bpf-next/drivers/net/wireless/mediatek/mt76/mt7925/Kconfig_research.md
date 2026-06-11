# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7925/Kconfig

Source group: `group-002841-86e58d019b81`
Grouped report: `Docs/researches/groups/group-002841-86e58d019b81_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7925/Kconfig`
- Purpose: Kconfig surface for MT7925 common, PCIe, and USB driver variants.
- Important symbols/config: `MT7925_COMMON` selects `MT792x_LIB` and `WANT_DEV_COREDUMP`; `MT7925E` depends on `MAC80211` and `PCI`; `MT7925U` depends on `MAC80211` and `USB` and additionally selects `MT792x_USB`.
- Integration/risk/study: This file is the build-time gate for the MT7925 subtree. The help text explicitly positions MT7925 as 802.11be, 2x2, 160 MHz hardware, which matches later EHT/MLO-oriented code.
