# Research: sources/bpf-next/drivers/media/pci/saa7164/saa7164-cards.c

Source group: `group-002173-69150f13d0d2`
Grouped report: `Docs/researches/groups/group-002173-69150f13d0d2_research.md`

## `sources/bpf-next/drivers/media/pci/saa7164/saa7164-cards.c`
Contains static board definitions and PCI subsystem-ID mapping for supported SAA7164 cards, plus helpers for GPIO reset sequencing, EEPROM-based board info reporting, and virtual-I2C unit/address translation. Key symbols are `saa7164_boards[]`, `saa7164_subids[]`, `saa7164_gpio_setup()`, `saa7164_card_setup()`, `saa7164_i2caddr_to_unitid()`, `saa7164_i2caddr_to_reglen()`, and `saa7164_unitid_name()`; it depends on `tveeprom`, board-specific unit tables, and the API GPIO/EEPROM helpers. Risks/study notes: this file is a compatibility database as much as code, unit IDs and register-width metadata are critical for virtual-I2C correctness, and unknown boards fall back to manual `card=<n>` selection.
