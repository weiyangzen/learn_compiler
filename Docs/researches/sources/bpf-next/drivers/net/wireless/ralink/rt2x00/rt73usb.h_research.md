# Research: sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt73usb.h

Source group: `group-002853-4be353ae93d4`
Grouped report: `Docs/researches/groups/group-002853-4be353ae93d4_research.md`

## `sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt73usb.h`
- Purpose: RT73 USB register map and binary layout header; USB variant of the rt2x00 hardware contract.
- Important symbols: RF IDs (`RF5226` etc.), firmware constants (`FIRMWARE_RT2571`, `FIRMWARE_IMAGE_BASE`), MAC/TXRX/PHY/SEC CSR definitions, EEPROM field map, `hw_key_entry`, `hw_pairwise_ta_entry`, and USB descriptor fields (`TXD_W*`, `RXD_W*`).
- Dependencies/integration: consumed directly by `rt73usb.c`; requires core bitfield helpers and exact structure packing/endian handling.
- Risks/study notes: similar naming to `rt61pci.h` hides real hardware differences: beacon SRAM bases, WMM register offsets, firmware base, GPIO bits, and especially descriptor sizes (`6 * __le32` here vs larger PCI descriptors). This file is the authoritative ABI for USB TX/RX formatting.
