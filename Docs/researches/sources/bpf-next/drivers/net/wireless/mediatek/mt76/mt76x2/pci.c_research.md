# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x2/pci.c

Source group: `group-002837-ced114462dae`
Grouped report: `Docs/researches/groups/group-002837-ced114462dae_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x2/pci.c`
Purpose: PCIe bus driver entrypoint for MT76x2E devices. Important symbols: `mt76x2e_device_table`, `mt76x2e_probe/remove/suspend/resume`, and `drv_ops` wiring to shared x02 MMIO helpers plus x2 channel logic. Dependencies/integration: binds PCI core to shared mt76 allocation/MMIO/IRQ layers, then calls `mt76x2_register_device`; declares firmware requirements for module autoloading. Risks/study notes: suspend/resume mostly manages NAPI/tasklets/workers and defers full hardware reinit to `mt76x2_resume_device`, and the probe path contains several hard-coded ASPM/SSUSB fixups after registration.
