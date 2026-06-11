# Research: sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2800pci.c

Source group: `group-002851-ef5272f6c5c8`
Grouped report: `Docs/researches/groups/group-002851-ef5272f6c5c8_research.md`

## `sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2800pci.c`
- Purpose: PCI/PCIe frontend that binds RT2800 shared/MMIO logic into a concrete Linux PCI driver.
- Important symbols: module param `nohwcrypt`; EEPROM read path via `eeprom_93cx6`; MCU mailbox polling in `rt2800pci_mcu_status`; firmware selection/write helpers; `rt2800pci_set_device_state`; large `pci_device_id` table; `rt2800pci_ops`/`rt2800pci_rt2x00_ops`/`rt2800pci_rt2800_ops`.
- Dependencies: PCI core, 93cx6 EEPROM helper, MMIO transport helpers, generic RT2800 shared logic, and mac80211 callbacks.
- Integration role: defines the RT2800 PCI personality by wiring shared core hooks, then exposes it through `module_pci_driver`.
- Risks: MCU handshakes are synchronous polling loops with fixed retry count; failures are logged but state progression continues in some paths. EEPROM source selection prefers NVMEM, then efuse, then serial EEPROM, so platform provisioning errors may manifest as subtle configuration issues.
- Study notes: the three ops tables are the architectural seam: `ieee80211_ops` for mac80211, `rt2x00lib_ops` for generic core, `rt2800_ops` for RT2800 shared code.
