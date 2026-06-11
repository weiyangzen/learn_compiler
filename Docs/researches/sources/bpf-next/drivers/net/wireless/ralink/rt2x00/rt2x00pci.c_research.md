# Research: sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2x00pci.c

Source group: `group-002852-9f3898eb15a0`
Grouped report: `Docs/researches/groups/group-002852-9f3898eb15a0_research.md`

## `sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2x00pci.c`
- Purpose: generic PCI probe/remove/suspend/resume wrapper for rt2x00 PCI-family drivers.
- Important symbols: `rt2x00pci_probe()` enables the device, requests BARs, sets DMA/master/MWI, allocates `ieee80211_hw`, selects PCI vs PCIe interface type, maps BAR0, allocates EEPROM/RF shadow storage, records the PCI device ID in `chip.rt`, and calls `rt2x00lib_probe_dev()`. `rt2x00pci_remove()` and PM callbacks delegate teardown/suspend/resume to the common library.
- Dependencies: Linux PCI/DMA APIs, mac80211 `ieee80211_alloc_hw()`, and rt2x00 library/device ops.
- Integration role: chip drivers provide `struct rt2x00_ops`; this file provides the common PCI lifecycle wrapper so each driver only needs its device table and ops.
- Risks: DMA is restricted to 32-bit mask only. BAR mapping, EEPROM allocation, and RF allocation are all all-or-nothing; partial failures unwind via `rt2x00pci_free_reg()`. Probe stores `PCI_DEVICE_ID` into `chip.rt` for later device-specific EEPROM behavior, which is a subtle side-channel dependency.
- Study notes: the separation is clean: transport/lifecycle here, descriptor/MMIO transport in `rt2x00mmio.*`, and chip logic in files like `rt61pci.c`.
