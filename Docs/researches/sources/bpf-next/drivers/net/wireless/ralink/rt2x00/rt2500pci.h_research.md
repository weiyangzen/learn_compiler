# Research: sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2500pci.h

Source group: `group-002850-16e3d3c16f12`
Grouped report: `Docs/researches/groups/group-002850-16e3d3c16f12_research.md`

## `sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2500pci.h`

- Purpose: hardware ABI header for the PCI RT2560 variant. It defines RF IDs, chip revisions, CSR/EEPROM/BBP/RF address spaces, DMA descriptor layouts, and EEPROM field encodings that the rt2500pci driver code will program directly.
- Important symbols: `RF2522`..`RF5222`, `RT2560_VERSION_*`, `DEFAULT_RSSI_OFFSET`, register bases/sizes, `NUM_TX_QUEUES`, the large CSR block (`CSR0`..`UART2CSR4`), BBP/RF field macros, EEPROM words like `EEPROM_ANTENNA`, `EEPROM_TXPOWER_START`, descriptor sizes `TXD_DESC_SIZE`/`RXD_DESC_SIZE`, and txpower conversion helpers `TXPOWER_FROM_DEV` / `TXPOWER_TO_DEV`.
- Descriptor ABI: TX/RX descriptors are 11 little-endian 32-bit words each. The header defines exact ownership, retry, cipher, PLCP, IV/EIV, RSSI, and drop/status bit locations, so any writer/parser must match this layout exactly.
- Dependencies: relies on shared rt2x00 infrastructure for `FIELD8/16/32`, `clamp_t`, Linux integer types like `__le32`, and likely generic EEPROM/RF helpers in the core driver stack.
- Integration role: this file is the contract between the PCI transport driver and RT2560 silicon. It also exposes board data interpretation rules such as RSSI offset calibration and antenna defaults, which higher-level rt2x00/mac80211 code consumes indirectly through the device driver.
- Risks: almost everything is magic-number driven and hardware-order sensitive. A wrong bit mask, endian assumption, or descriptor size would break DMA or radio programming. Comments also admit uncertainty in places (`CSR2` invalid, debug/test/UART blocks, duplicated “PASS_CRC” comment), so some definitions are vendor-knowledge rather than self-evident semantics.
- Study notes: compare with `rt2500usb.h` to see how the same chipset family changes across transports. The PCI header uses a much denser 32-bit CSR map and richer descriptor format than USB, including explicit ring base registers and on-card encryption/decryption kick descriptors.
