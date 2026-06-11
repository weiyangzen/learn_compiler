# Research: sources/bpf-next/drivers/nvmem/lpc18xx_eeprom.c

Source group: `group-002938-09f6b64b08d6`
Grouped report: `Docs/researches/groups/group-002938-09f6b64b08d6_research.md`

## `sources/bpf-next/drivers/nvmem/lpc18xx_eeprom.c`
Purpose: read-write EEPROM-backed NVMEM provider for LPC18xx/LPC43xx.

Important symbols: register helpers, `lpc18xx_eeprom_busywait_until_prog()`, read and gather-write callbacks, and probe-time hardware setup for clock divider, auto-program mode, and power state. The last page is reserved and blocked from writes.

Dependencies/integration: requires separate `reg` and `mem` resources, an EEPROM clock, and reset control. Registers a 32-bit aligned NVMEM device.

Risks/study notes: write path programs one word at a time and waits after each write, so throughput is low. Power-up/down is done for every high-level read/write call. Reserved final page protection is enforced in software only.
