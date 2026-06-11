# Research: sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_eeprom.h

Source group: `group-001609-182bfb5ac1c4`
Grouped report: `Docs/researches/groups/group-001609-182bfb5ac1c4_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_eeprom.h`
Purpose: declares EEPROM table versions, threshold policy constants, on-media table/record metadata, and the direct EEPROM control structure/API. Important symbols: `RAS_TABLE_VER_*`, `NONSTOP_OVER_THRESHOLD`, `struct ras_eeprom_table_header`, `struct ras_eeprom_control`, `struct eeprom_umc_record`, `EEPROM_RECORD_SETUP_UMC_ADDR_AND_NPS`; integration role is the schema contract shared by EEPROM, UMC, and higher-level health/status code; study note: only part of `eeprom_umc_record` is serialized, while `cur_nps_*` fields are runtime-only reconstruction helpers.
