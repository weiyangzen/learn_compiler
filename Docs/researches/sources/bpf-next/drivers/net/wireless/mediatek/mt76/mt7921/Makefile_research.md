# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7921/Makefile

Source group: `group-002840-f115b285828f`
Grouped report: `Docs/researches/groups/group-002840-f115b285828f_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7921/Makefile`
- Purpose: object composition for MT7921 builds across common core and bus-specific frontends.
- Important symbols/config: `mt7921-common-y := mac.o mcu.o main.o init.o debugfs.o`; testmode is conditional on `CONFIG_NL80211_TESTMODE`; `mt7921e`, `mt7921s`, `mt7921u` each add transport-specific objects.
- Dependencies: Kconfig symbols from `Kconfig`.
- Integration role: shows architectural split: common MAC/MCU/mac80211 logic in `mt7921-common.o`, transport glue in PCI/SDIO/USB modules.
- Risks: conditional inclusion means testmode code is absent unless enabled, which affects symbol reachability and review expectations.
- Study notes: useful quick map of which files belong to platform-agnostic logic versus bus glue.
