# Research: sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_eeprom.c

Source group: `group-001609-182bfb5ac1c4`
Grouped report: `Docs/researches/groups/group-001609-182bfb5ac1c4_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_eeprom.c`
Purpose: direct-I2C EEPROM backend for persisting retired bad-page records in an on-device circular table with checksum and threshold/RMA state. Important symbols: `ras_eeprom_hw_init`, `ras_eeprom_reset_table`, `ras_eeprom_append`, `ras_eeprom_read`, `ras_eeprom_check_storage_status`, `__eeprom_xfer`; depends on `ras_eeprom_sys_func` hooks, GPU reset locking from `ras_core`, and UMC bad-page accounting; integration role is the non-firmware persistence path used by `ras_core_eeprom_recovery` and UMC retirement; risks: public `ras_eeprom_append` rejects `num + ras_num_recs > max` even though lower-level write logic supports wrap/overwrite, write latency is fixed `msleep(10)`, and correctness relies on raw byte-serialized formats rather than `sizeof(struct eeprom_umc_record)`.
