# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7615/pci_init.c

Source group: `group-002835-f703c277e84c`
Grouped report: `Docs/researches/groups/group-002835-f703c277e84c_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7615/pci_init.c`
- Purpose: performs PCI/MMIO hardware bring-up and higher-level device registration/unregistration.
- Important symbols: `mt7615_pci_init_work()` retries `mt7615_mcu_init()` on `-EAGAIN`; `mt7615_init_hardware()` clears pending interrupts, initializes EEPROM and DMA, sets `MT76_STATE_INITIALIZED`, and allocates the reserved global WCID.
- Integration role: `mt7615_register_device()` initializes common device state, LED callbacks, optional MT7622 WMAC support, hardware, mac80211 registration, thermal support, async MCU init work, txpower tables, optional ext PHY, and debugfs.
- Dependencies: uses `mac.h`, `eeprom.h`, `mt76_register_device()`, and many prototypes from `mt7615.h`.
- Risks: async MCU initialization means parts of the device exist before firmware is ready; teardown relies on `mt7615_wait_for_mcu_init()` to decide whether `mt7615_mcu_exit()` is safe.
- Study notes: this file is the lifecycle bridge between transport probe and runtime functionality.
