# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x0/pci.c

Source group: `group-002836-76d6c08fa83e`
Grouped report: `Docs/researches/groups/group-002836-76d6c08fa83e_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x0/pci.c`
- Purpose: PCIe transport driver for MT76x0E devices, including probe/remove, mac80211 ops, start/stop, suspend/resume, and initial registration.
- Important symbols: `mt76x0e_ops`, `mt76x0e_probe`, `mt76x0e_init_hardware`, `mt76x0e_register_device`, suspend/resume paths, and PCI ID table for `0x7610/0x7630/0x7650`.
- Dependencies: PCI core, mt76 core allocation/MMIO helpers, shared mt76x02 TX/RX/mac80211 callbacks, local MCU init, and common MT76x0 hardware init/register functions.
- Integration role: owns the PCIe lifecycle and wires the common radio logic into the bus-specific DMA/interrupt environment.
- Risks: shutdown/resume ordering is delicate; DMA, NAPI, and worker enable/disable must stay consistent. Some hardware special-casing is keyed directly on chip IDs and EEPROM bits.
- Study notes: the file mostly composes existing helpers. Focus on lifecycle transitions rather than packet logic.
