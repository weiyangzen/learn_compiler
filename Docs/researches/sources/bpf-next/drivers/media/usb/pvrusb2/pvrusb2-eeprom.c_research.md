# Research: sources/bpf-next/drivers/media/usb/pvrusb2/pvrusb2-eeprom.c

Source group: `group-002265-829c31fbadc4`
Grouped report: `Docs/researches/groups/group-002265-829c31fbadc4_research.md`

## `sources/bpf-next/drivers/media/usb/pvrusb2/pvrusb2-eeprom.c`
**Purpose:** Fetch and interpret Hauppauge EEPROM contents to discover tuner and board metadata. **Key symbols/config:** `pvr2_eeprom_fetch()`, `pvr2_eeprom_analyze()`, `EEPROM_SIZE 128`, use of `tveeprom_hauppauge_analog()`. **Deps/integration:** uses the pvrusb2 I2C adapter and updates hardware fields like `tuner_type`, `serial_number`, and `std_mask_eeprom`. **Risks:** address interpretation is heuristic (`addr & 0x80` shift, odd-address means 16-bit EEPROM addressing); only the last 128 bytes are read. **Study notes:** this file explains how some board properties are discovered dynamically instead of coming only from static descriptors.
