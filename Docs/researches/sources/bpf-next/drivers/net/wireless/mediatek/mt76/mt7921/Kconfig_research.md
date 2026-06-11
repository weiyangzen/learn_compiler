# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7921/Kconfig

Source group: `group-002840-f115b285828f`
Grouped report: `Docs/researches/groups/group-002840-f115b285828f_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7921/Kconfig`
- Purpose: Kconfig surface for MT7921 family buses and shared core.
- Important symbols/config: `MT7921_COMMON` selects `MT792x_LIB` and coredump support; bus-specific `MT7921E`/`MT7921S`/`MT7921U` depend on `PCI`/`MMC`/`USB` and `MAC80211`.
- Dependencies: standard kernel Kconfig symbols plus `MT76_SDIO` and `MT792x_USB`.
- Integration role: controls which transport frontends and shared objects are built; `CONFIG_NL80211_TESTMODE` later influences `Makefile`.
- Risks: none in logic, but feature availability is split across transport choices and may hide code paths during review/testing.
- Study notes: this file is the build-time topology for the MT7921 subtree: one common core plus three bus frontends.
