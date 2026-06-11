# Research: sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2500usb.h

Source group: `group-002850-16e3d3c16f12`
Grouped report: `Docs/researches/groups/group-002850-16e3d3c16f12_research.md`

## `sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2500usb.h`

- Purpose: register/EEPROM/descriptor definition header for the RT2570 USB device. It is the companion hardware map consumed by `rt2500usb.c`.
- Important symbols: RF IDs and `RT2570_VERSION_*`; layout constants `CSR_REG_BASE`, `EEPROM_SIZE`, `BBP_SIZE`, `RF_SIZE`; 16-bit CSR map (`MAC_CSR*`, `TXRX_CSR*`, `PHY_CSR*`, `STA_CSR*`); EEPROM words for antenna, NIC config, BBP tuning, VGC/R17/R24/R25/R61, RSSI calibration; `KEY_ENTRY()` for shared-key storage; descriptor sizes `TXD_DESC_SIZE` and `RXD_DESC_SIZE`; txpower helpers.
- ABI details: unlike the PCI variant, the control register space is mostly 16-bit and the USB TX/RX descriptors are shorter (`5` and `4` dwords). The field macros define the exact packet format that `rt2500usb_write_tx_desc()` and `rt2500usb_fill_rxdone()` serialize/parse.
- Dependencies: expects shared `FIELD8/16/32` macros, Linux endian types, and generic helpers like `clamp_t`. It does not stand alone; it is a pure hardware-contract header.
- Integration role: gives the transport driver a complete naming layer over vendor register offsets, EEPROM layout, RF programming fields, and descriptor words. `rt2500usb.c` uses it for nearly every hardware touchpoint.
- Risks: the file mixes 16-bit CSR programming with 32-bit descriptor words and hardcoded EEPROM schemas; any mismatch in width assumptions will be subtle and destructive. Some names reflect partial documentation rather than proven semantics (`PHY_CSR2` comment explicitly says fields are “dummy”/unclear).
- Study notes: this header explains many otherwise opaque operations in `rt2500usb.c`, especially key setup (`TXRX_CSR0`), beacon sync (`TXRX_CSR18-20`), BBP/RF busy handling (`PHY_CSR7-10`), GPIO rfkill polling (`MAC_CSR19`), and EEPROM fallback initialization. It is also useful to compare with `rt2500pci.h` to see which concepts are shared across chips and which are transport-specific.
