# Research: sources/bpf-next/drivers/net/wireless/zydas/zd1211rw/Makefile

Source group: `group-002919-642886530bad`
Grouped report: `Docs/researches/groups/group-002919-642886530bad_research.md`

## `sources/bpf-next/drivers/net/wireless/zydas/zd1211rw/Makefile`
- Purpose: object composition for the `zd1211rw` driver.
- Important build symbols: `zd1211rw-objs` aggregates chip logic (`zd_chip.o`), mac80211-facing logic (`zd_mac.o`), RF frontend implementations (`zd_rf_*`), common RF code (`zd_rf.o`), and USB transport (`zd_usb.o`).
- Dependencies/integration: the module is built as a single composite object `zd1211rw.o` when `CONFIG_ZD1211RW` is enabled. `ccflags-$(CONFIG_ZD1211RW_DEBUG) := -DDEBUG` injects compile-time debug code across the whole driver.
- Risks: RF support is split across several per-chip objects, so hardware coverage and behavior depend on runtime selection logic elsewhere; this file only shows the breadth of supported RF frontends, not how safely they are chosen.
- Study notes: the object list is a quick architecture map: USB bus layer, MAC layer, chip core, and multiple RF backends.
