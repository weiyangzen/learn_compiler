# Research: sources/bpf-next/drivers/media/pci/cx23885/netup-eeprom.h

Source group: `group-002161-81f1565a5527`
Grouped report: `Docs/researches/groups/group-002161-81f1565a5527_research.md`

## `sources/bpf-next/drivers/media/pci/cx23885/netup-eeprom.h`
Purpose: data model and prototypes for NetUP EEPROM-derived board identity. Important symbols: `struct netup_port_info`, `struct netup_card_info`, `netup_eeprom_read()`, `netup_get_card_info()`. Dependencies/integration: relies on kernel integer types and `struct i2c_adapter`; used by board-init code that needs revision/MAC information. Risks/study: structure layout is straightforward; the only notable behavior is that MACs are exposed as two fixed 6-byte arrays.
