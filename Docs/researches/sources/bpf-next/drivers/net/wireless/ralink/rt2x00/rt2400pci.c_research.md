# Research: sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2400pci.c

Source group: `group-002849-825c475b14aa`
Grouped report: `Docs/researches/groups/group-002849-825c475b14aa_research.md`

## `sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2400pci.c`
- Purpose: full PCI/PCMCIA driver implementation for RT2460-class hardware using the rt2x00 framework.
- Important symbols: BBP/RF/EEPROM access helpers, config handlers (`config_filter/intf/erp/ant/channel/ps`), queue control, register/ring initialization, IRQ/tasklet pipeline, EEPROM validation/init, RF channel tables, `rt2400pci_ops`, and PCI probe table.
- Dependencies: rt2x00 core/MMIO/PCI layers, mac80211 ops, EEPROM 93cx6, extensive register/bitfield definitions from `rt2400pci.h`.
- Integration role: chip-specific backend plugged into generic rt2x00 interfaces through `struct rt2x00lib_ops`, `struct ieee80211_ops`, and `struct rt2x00_ops`.
- Risks: very register-programming heavy, with many magic constants and ordering constraints. BBP/RF accesses depend on busy polling and can fail. Queue ownership/descriptor writes rely on exact final write ordering. Interrupt masking/unmasking is tasklet-coordinated and easy to break. Hardware capability assumptions are encoded in EEPROM parsing and RF table selection.
- Study notes: good entry points are `rt2400pci_probe_hw()`, `rt2400pci_set_device_state()`, `rt2400pci_interrupt()`, and `rt2400pci_write_tx_desc()`. The code shows an older mac80211 driver model using tasklets and chip-specific PLCP programming.
