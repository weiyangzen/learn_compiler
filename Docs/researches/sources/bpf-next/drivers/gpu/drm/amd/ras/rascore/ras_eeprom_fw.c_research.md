# Research: sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_eeprom_fw.c

Source group: `group-001609-182bfb5ac1c4`
Grouped report: `Docs/researches/groups/group-001609-182bfb5ac1c4_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_eeprom_fw.c`
Purpose: firmware-managed bad-page table backend using MP1/SMU messages instead of raw I2C access. Important symbols: `ras_fw_init_feature_flags`, `ras_fw_eeprom_supported`, `ras_fw_get_badpage_count`, `ras_fw_eeprom_read_idx`, `ras_fw_eeprom_update_record`, `ras_fw_eeprom_hw_init`; depends on `ras_mp1.sys_func->mp1_send_eeprom_msg`, UMC IPID parsing, and the same threshold/RMA policy as direct EEPROM; integration role is the alternate persistence path selected by `ras_fw_features`; risks: capacity is hardcoded to `4000`, `ras_fw_get_timestamp` only fetches a 32-bit value into `uint64_t`, and `ras_fw_eeprom_append` only mirrors local counters/bitmaps rather than performing an explicit write itself.
