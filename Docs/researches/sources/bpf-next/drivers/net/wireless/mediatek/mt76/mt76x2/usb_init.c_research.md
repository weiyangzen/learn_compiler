# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x2/usb_init.c

Source group: `group-002838-130df36fd793`
Grouped report: `Docs/researches/groups/group-002838-130df36fd793_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x2/usb_init.c`
Purpose: USB hardware bring-up and teardown for MT76x2U: power, RF, EEPROM fetch, DMA setup, MAC reset, queue/key table reset, and final device registration.

Important symbols/configuration: `mt76x2u_init_dma()` enables USB bulk RX/TX and explicitly disables RX aggregation to keep one frame per URB; `mt76x2u_power_on[_rf/_rf_patch]()` toggles vendor CFG registers for MTCMOS/BBP/RF domains; `mt76x2u_init_eeprom()` reads the full EEPROM window via MMIO; `mt76x2u_init_hardware()` sequences WLAN reset, firmware init, DMA idle wait, MCU init, MAC reset, WCID/key table clearing, beacon config, CR load, PHY path/TXDAC setup, then stops MAC; `mt76x2u_register_device()` allocates MCU buffer/queues, initializes hardware, decides VHT support by ASIC revision, registers the mac80211 device, and seeds txpower/debugfs.

Dependencies: low-level register access, mt76 USB queue allocation, firmware init in `usb_mcu.c`, MAC reset/stop in `usb_mac.c`, EEPROM parsing, mt76x02 device init, and mac80211 registration.

Integration role: central transport-specific initialization layer between probe and the runtime IEEE80211 ops.

Risks: bring-up is strongly ordered and register-magic heavy; failure after partial hardware power-on must rely on cleanup paths; VHT is disabled for revision `0x76320044` via hardcoded revision check.

Study notes: read this as the definitive startup sequence for USB variants; it also shows which persistent device state is sourced from EEPROM before runtime operation.
