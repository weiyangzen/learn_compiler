# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7915/Makefile

Source group: `group-002838-130df36fd793`
Grouped report: `Docs/researches/groups/group-002838-130df36fd793_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7915/Makefile`
Purpose: object composition for the mt7915 driver.

Important symbols/configuration: base object `mt7915e.o` is built from `pci.o init.o dma.o eeprom.o main.o mcu.o mac.o debugfs.o mmio.o`; optional objects add `testmode.o`, `soc.o`, and `coredump.o` behind `CONFIG_NL80211_TESTMODE`, `CONFIG_MT798X_WMAC`, and `CONFIG_DEV_COREDUMP`.

Dependencies: direct mapping from Kconfig to translation units.

Integration role: shows which source files are always part of the PCIe driver versus feature-gated.

Risks: `coredump.o` is independently gated by `CONFIG_DEV_COREDUMP`, so code in headers must compile cleanly with stubs when absent.

Study notes: the main research subset spans both unconditional core files and this optional coredump path.
