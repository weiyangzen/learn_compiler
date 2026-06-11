# Research: sources/bpf-next/drivers/scsi/qla4xxx/ql4_nvram.c

Source group: `group-003270-ab05843ac45f`
Grouped report: `Docs/researches/groups/group-003270-ab05843ac45f_research.md`

## `sources/bpf-next/drivers/scsi/qla4xxx/ql4_nvram.c`

- Purpose: low-level EEPROM/NVRAM bit-banging for 40xx-era adapters and hardware semaphore helpers for flash/NVRAM/shared resource arbitration.
- Important symbols: `eeprom_cmd`, `eeprom_readword`, `rd_nvram_word`, `rd_nvram_byte`, `qla4xxx_is_nvram_configuration_valid`, `ql4xxx_sem_spinlock`, `ql4xxx_sem_lock`, and `ql4xxx_sem_unlock`.
- Dependencies/configuration: depends on EEPROM geometry/constants from `ql4_nvram.h`, register access helpers like `isp_nvram()`/`isp_semaphore()`, and `ha->hardware_lock`.
- Integration role: used during early bring-up to validate and read persistent board configuration, and during flash/NVRAM operations to coordinate ownership with firmware/other functions.
- Risks: hardware access is timing-sensitive and serialized manually; checksum validation only checks additive sum-to-zero, so it proves integrity weakly; callers must respect locking expectations around raw NVRAM reads.
- Study notes: `fm93c56a_*` functions are direct serial EEPROM transactions implemented in software by toggling DO/CS/CLK bits. The semaphore helpers use register “mask in upper 16 bits / value in lower bits” conventions that match `set_rmask()` semantics elsewhere.
