# Research: sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_eeprom_fw.h

Source group: `group-001609-182bfb5ac1c4`
Grouped report: `Docs/researches/groups/group-001609-182bfb5ac1c4_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_eeprom_fw.h`
Purpose: firmware-EEPROM control state and function declarations. Important symbols: `struct ras_fw_eeprom_control`, `ras_fw_eeprom_read_idx`, `ras_fw_eeprom_update_record`, `ras_fw_eeprom_check_gpu_status`; integration role is the public contract used by `ras_core`, `ras_umc`, and feature detection; study note: this backend tracks only aggregate record state locally, leaving record storage details behind SMU commands.
