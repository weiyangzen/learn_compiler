# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x2/pci_init.c

Source group: `group-002837-ced114462dae`
Grouped report: `Docs/researches/groups/group-002837-ced114462dae_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x2/pci_init.c`
Purpose: MT76x2 PCIe hardware initialization, power-on, MAC reset, resume, cleanup, and device registration. Important symbols: `mt76x2_mac_reset`, `mt76x2_power_on`, `mt76x2_resume_device`, `mt76x2_init_hardware`, `mt76x2_stop_hardware`, `mt76x2_register_device`. Dependencies/integration: layers x2-specific reset/power sequences over shared x02 DMA/MAC/debugfs/device registration. Risks/study notes: reset has “hard” and partial modes, writes default WCID/key state only in hard reset, power-on sequences are register-order sensitive, and register-device failure stops hardware but does not unwind all earlier allocations by itself.
