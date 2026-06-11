# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7925/Makefile

Source group: `group-002841-86e58d019b81`
Grouped report: `Docs/researches/groups/group-002841-86e58d019b81_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7925/Makefile`
- Purpose: Build composition for MT7925 common code and per-bus frontends.
- Important symbols/config: `mt7925-common-y := mac.o mcu.o regd.o main.o init.o debugfs.o`; `testmode.o` is added only under `CONFIG_NL80211_TESTMODE`; `mt7925e-y` is PCI-specific and `mt7925u-y` is just `usb.o`.
- Integration/risk/study: The split makes `main.c`, `mac.c`, and `mcu.c` the shared core, while transport files stay thin. Testmode is intentionally optional at build time.
