# Research: sources/bpf-next/drivers/gpu/drm/amd/ras/ras_mgr/amdgpu_ras_eeprom_i2c.h

Source group: `group-001608-bce0a60e4778`
Grouped report: `Docs/researches/groups/group-001608-bce0a60e4778_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/ras/ras_mgr/amdgpu_ras_eeprom_i2c.h`
Purpose: header exposing the AMDGPU I2C EEPROM backend descriptor.

Important symbols/configuration:
- Exports `amdgpu_ras_eeprom_i2c_sys_func`.

Dependencies:
- Includes `ras.h` for `struct ras_eeprom_sys_func`.

Integration role:
- Lets manager init wire this EEPROM implementation into rascore config.

Risks:
- None beyond the backend implementation itself.

Study notes:
- Minimal adapter header.
