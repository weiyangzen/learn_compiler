# Research: sources/bpf-next/drivers/media/common/ttpci-eeprom.c

Source group: `group-002102-1a89837a35bf`
Grouped report: `Docs/researches/groups/group-002102-1a89837a35bf_research.md`

## `sources/bpf-next/drivers/media/common/ttpci-eeprom.c`
- EEPROM utility for Technotrend/Siemens/Hauppauge PCI DVB cards: reads a 20-byte encoded blob over I2C, decodes/verifies the MAC address, and exports helpers for direct decode and adapter parsing.
- Core functions are `check_mac_tt()`, `ttpci_eeprom_decode_mac()`, `ttpci_eeprom_read_encodedMAC()`, and `ttpci_eeprom_parse_mac()`; risks/study notes are the duplicated decode logic (`getmac_tt()` vs exported function), the fixed EEPROM address/offset (`0x50`, `0xcc`), and the fact that parse failures zero the proposed MAC, which is safe but can hide why probing failed unless logs are enabled.
