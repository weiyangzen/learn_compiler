# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x2/Makefile

Source group: `group-002837-ced114462dae`
Grouped report: `Docs/researches/groups/group-002837-ced114462dae_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x2/Makefile`
Purpose: object composition for mt76x2 common, PCIe, and USB modules. Important symbols/configuration: `mt76x2-common-y`, `mt76x2e-y`, `mt76x2u-y`; common code is `eeprom.o mac.o init.o phy.o mcu.o`. Dependencies/integration: maps Kconfig symbols to compilation units and shows the shared-vs-bus-specific partition. Risks/study notes: useful roadmap for studying code paths; files outside this manifest are still part of complete x2 USB builds.
