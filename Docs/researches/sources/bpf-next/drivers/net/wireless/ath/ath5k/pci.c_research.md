# Research: sources/bpf-next/drivers/net/wireless/ath/ath5k/pci.c

Source group: `group-002747-9acc4111092e`
Grouped report: `Docs/researches/groups/group-002747-9acc4111092e_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath5k/pci.c`
- Purpose: provides the PCI transport/bus glue for ath5k, including device ID matching, MMIO mapping, EEPROM access over PCI registers, MAC-address extraction, power-management hooks, and driver probe/remove.
- Important symbols: `ath5k_pci_id_table`, `ath_pci_bus_ops`, `ath5k_pci_probe`, `ath5k_pci_remove`, `ath5k_pci_eeprom_read`, `ath5k_pci_eeprom_read_mac`, `ath5k_hw_read_srev`, and suspend/resume helpers.
- Configuration behavior: probe disables PCIe L0s ASPM, forces 32-bit DMA, repairs/sets cache line size and latency timer, disables `RETRY_TIMEOUT` at config offset `0x41`, requests BAR0, ioremaps it, allocates `ieee80211_hw`, then calls `ath5k_init_ah` with PCI-specific bus ops.
- Dependencies: Linux PCI/DMA/module APIs, common ath bus abstraction from `../ath.h`, ath5k core init/deinit routines, and register-level EEPROM protocol definitions from `reg.h`.
- Integration role: this is the entry point that makes the generic ath5k hardware logic usable on PCI devices. EEPROM reads and MAC extraction here back the higher-level EEPROM parser and identity setup.
- Risks: EEPROM access is polling-based with timeouts and generation-specific command sequences; only 32-bit DMA is supported; PCI config-space tweaks are hardcoded and important for stability/power; suspend/resume restores only a subset of PCI config and LED state, leaving full radio restart to other layers.
- Study notes: the `ath_bus_ops` abstraction is the key interface boundary. `ath5k_pci_eeprom_read` underpins the `AR5K_EEPROM_READ` macro used throughout `eeprom.c`.
