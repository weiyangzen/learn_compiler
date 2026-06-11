# Research: sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2400pci.h

Source group: `group-002849-825c475b14aa`
Grouped report: `Docs/researches/groups/group-002849-825c475b14aa_research.md`

## `sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2400pci.h`
- Purpose: hardware definition header for RT2400 PCI devices: register map, bitfields, EEPROM format, descriptor layout, RF IDs, and txpower conversion macros.
- Important symbols: CSR/TXCSR/RXCSR/BBPCSR/RFCSR field macros, EEPROM offsets and fields, descriptor word layouts, `RF2420/RF2421`, `DEFAULT_RSSI_OFFSET`, and `TXPOWER_FROM_DEV` / `TXPOWER_TO_DEV`.
- Dependencies: rt2x00 field macros such as `FIELD32/FIELD16/FIELD8`.
- Integration role: provides the ABI between driver code and device registers/descriptors; `rt2400pci.c` is essentially an interpreter of this header.
- Risks: several comments mention reversed txpower semantics unique to this chip; misuse will invert power handling. Descriptor/register fields are low-level and non-self-validating. Any mismatch with actual hardware docs is catastrophic.
- Study notes: the header is the quickest way to decode what `rt2400pci.c` is doing when it reads/writes magic numbers.
