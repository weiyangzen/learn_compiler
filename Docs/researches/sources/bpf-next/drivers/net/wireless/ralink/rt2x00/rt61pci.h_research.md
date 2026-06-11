# Research: sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt61pci.h

Source group: `group-002853-4be353ae93d4`
Grouped report: `Docs/researches/groups/group-002853-4be353ae93d4_research.md`

## `sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt61pci.h`
- Purpose: hardware contract for the PCI `rt61pci` driver: PCI/RF IDs, CSR/EEPROM/BBP/RF address maps, firmware names, key-table layout, DMA descriptor bitfields, and EEPROM calibration fields.
- Important symbols: `HOST_CMD_CSR`/`MAC_CSR*`/`TXRX_CSR*`/`PHY_CSR*`/`SEC_CSR*`, key entry structs, `TXD_W*` and `RXD_W*` descriptor fields, `FIRMWARE_RT2561*`, `TXPOWER_FROM_DEV`/`TXPOWER_TO_DEV`.
- Dependencies/integration: assumes `FIELD8/16/32`, endian types, `clamp_t`, packed structs, and companion driver code that reads/writes registers and fills descriptors exactly to this ABI.
- Risks/study notes: many semantics are encoded only in comments; some fields are explicitly “guessed” (`BBP_R4` antenna semantics, `RXD_W4_ICV`), so descriptor/register interpretation is fragile. Compare against `rt73usb.h` to see how closely related rt2x00 chips diverge in register layout and descriptor size.
