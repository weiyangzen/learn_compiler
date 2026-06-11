# Research: sources/bpf-next/drivers/nvmem/qnap-mcu-eeprom.c

Source group: `group-002938-09f6b64b08d6`
Grouped report: `Docs/researches/groups/group-002938-09f6b64b08d6_research.md`

## `sources/bpf-next/drivers/nvmem/qnap-mcu-eeprom.c`
Purpose: read-only EEPROM provider that proxies requests through a QNAP MCU command interface.

Important symbols: `qnap_mcu_eeprom_read_block()` sends command `{ 0xf7, 0xa1, offset, bytes }`, verifies the echoed header, and copies the returned data; top-level `qnap_mcu_eeprom_read()` chunks reads into 32-byte blocks. Probe binds as a platform child and reuses the parent OF node.

Dependencies/integration: depends on parent `qnap_mcu_exec()` transport and registers an `NVMEM_TYPE_EEPROM` device.

Risks/study notes: command protocol is strict and block-oriented. Maximum visible size is hard-coded to 256 bytes from empirical testing, not queried dynamically.
