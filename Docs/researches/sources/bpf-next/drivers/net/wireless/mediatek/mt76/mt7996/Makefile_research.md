# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7996/Makefile

Source group: `group-002842-1daadb194b67`
Grouped report: `Docs/researches/groups/group-002842-1daadb194b67_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7996/Makefile`
Purpose: build recipe for the MT7996 driver objects.

Important symbols/configuration: core module `mt7996e.o` is composed from `pci.o init.o dma.o eeprom.o main.o mcu.o mac.o debugfs.o mmio.o`; `npu.o` and `coredump.o` are conditional on `CONFIG_MT7996_NPU` and `CONFIG_DEV_COREDUMP`.

Dependencies/integration: directly reflects source-level subsystem partitioning: DMA, EEPROM, MCU, debugfs, and optional coredump/NPU.

Risks/study notes: useful map for prioritizing code reading order and for spotting that coredump support is compile-time optional despite Kconfig selecting devcoredump support upstream.
