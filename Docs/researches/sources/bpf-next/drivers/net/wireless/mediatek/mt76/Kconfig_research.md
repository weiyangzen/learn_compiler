# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/Kconfig

Source group: `group-002832-798216692101`
Grouped report: `Docs/researches/groups/group-002832-798216692101_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/Kconfig`
- Purpose: configuration graph for the shared `mt76` stack, transport layers, reusable chipset libraries, and per-chip families.
- Important symbols/config: hidden/tristate cores like `MT76_CORE`, transports `MT76_USB`/`MT76_SDIO`, reusable libs (`MT76x02_LIB`, `MT76_CONNAC_LIB`, `MT792x_LIB`), optional `MT76_NPU`, and sourced family Kconfigs for `mt76x0`, `mt7615`, `mt7915`, `mt7921`, `mt7996`, `mt7925`, etc.
- Dependencies/integration/risk/study: `select` chains are central here, especially `MT76_CORE -> PAGE_POOL` and library symbols pulling in common code automatically. This file defines how feature sets compose across families and buses. Main study note: many options are intentionally non-user-facing plumbing symbols, so build behavior often comes from indirect selects rather than direct menu choices.
