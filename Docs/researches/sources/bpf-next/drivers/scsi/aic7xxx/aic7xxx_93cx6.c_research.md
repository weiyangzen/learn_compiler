# Research: sources/bpf-next/drivers/scsi/aic7xxx/aic7xxx_93cx6.c

Source group: `group-003173-402fd471a114`
Grouped report: `Docs/researches/groups/group-003173-402fd471a114_research.md`

## `sources/bpf-next/drivers/scsi/aic7xxx/aic7xxx_93cx6.c`
- Purpose: bit-banged serial EEPROM read/write/checksum support for 93C46/56/66-class chips used to store board configuration.
- Important symbols: `struct seeprom_cmd`; opcode tables `seeprom_ewen`, `seeprom_ewds`, long variants, `seeprom_write`, `seeprom_read`; helper routines `send_seeprom_cmd()` and `reset_seeprom()`; public APIs `ahc_read_seeprom()`, `ahc_write_seeprom()`, and `ahc_verify_cksum()`.
- Dependencies: hardware access is abstracted through macros from `aic7xxx_93cx6.h`, which call `ahc_inb/outb` and device-write flushes; checksum verification depends on the layout of `struct seeprom_config`.
- Integration role: low-level persistence layer used by board attach and procfs write code to import/export controller NVRAM settings.
- Risks: entirely timing/order sensitive; `CLOCK_PULSE` busy-waits on ready bits; write support assumes only C46 or C56_66 address widths; checksum validation only checks additive checksum, not semantic correctness.
- Study notes: read this after `aic7xxx_93cx6.h`; the code is straightforward bit-serial protocol logic and is a good anchor for understanding how board config enters the driver.
