# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_ras_eeprom.h

Source group: `group-001328-d22475b9937e`
Grouped report: `Docs/researches/groups/group-001328-d22475b9937e_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_ras_eeprom.h`
- Purpose: defines the persistent RAS table format and the control structure used by both the core RAS subsystem and EEPROM/SMU backends.
- Important symbols: `RAS_TABLE_VER_V1`, `RAS_TABLE_VER_V2_1`, `RAS_TABLE_VER_V3`; `enum amdgpu_ras_gpu_health_status`; `enum amdgpu_ras_eeprom_err_type`.
- Key types: `struct amdgpu_ras_eeprom_table_header`, `struct amdgpu_ras_eeprom_table_ras_info`, `struct amdgpu_ras_eeprom_control`, and packed `struct eeprom_table_record`.
- Integration role: `amdgpu_ras_eeprom_control` tracks table offsets, current/old record counts, bad-page counts, the first-read index in the circular table, the bad-channel bitmap, and the mutex guarding persistent-table access. `eeprom_table_record` is the interchange format used by recovery, load/save, and SMU parsing code.
- Dependencies: only lightly depends on Linux I2C types here, but it is consumed directly by `amdgpu_ras.h`, `amdgpu_ras.c`, and `amdgpu_ras_eeprom.c`.
- Risks: the packed structures are format-critical. The unions in `eeprom_table_record` (`address|offset`, `bank|cu`) change meaning by context, so callers must already know whether they are working with physical-address records, MCA-derived records, or firmware-managed entries.
- Study notes: read this header together with the encoder/decoder functions in `amdgpu_ras_eeprom.c`; the header gives the stable schema, while the `.c` file explains the actual version-specific storage and interpretation rules.
