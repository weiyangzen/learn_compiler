# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x2/pci_mcu.c

Source group: `group-002837-ced114462dae`
Grouped report: `Docs/researches/groups/group-002837-ced114462dae_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x2/pci_mcu.c`
Purpose: PCIe-specific firmware and ROM patch loading plus MCU ops installation. Important symbols: `mt76pci_load_rom_patch`, `mt76pci_load_firmware`, `mt76pci_mcu_restart`, `mt76x2_mcu_init`. Dependencies/integration: uses common firmware header structs, EEPROM xtal option bits, MMIO remap registers, and plugs generic x02 MCU message send/parse into a PCIe restart-capable `mt76_mcu_ops`. Risks/study notes: ROM patch loading uses a hardware semaphore and revision-dependent completion bit, firmware ILM/DLM placement depends on chip revision, and restart path must reset MAC before reflashing firmware.
