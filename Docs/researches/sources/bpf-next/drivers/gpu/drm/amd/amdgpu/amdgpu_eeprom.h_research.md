# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_eeprom.h

Source group: `group-001324-5df64c7cee37`
Grouped report: `Docs/researches/groups/group-001324-5df64c7cee37_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_eeprom.h`
- Purpose: public header for the EEPROM helper API.
- Important symbols/config: declares `amdgpu_eeprom_read()` and `amdgpu_eeprom_write()` over a Linux `i2c_adapter`.
- Dependencies: only `linux/i2c.h`.
- Integration role: consumed by higher-level EEPROM clients such as FRU readers.
- Risks/study notes: header is intentionally thin; semantics such as 19-bit addressing and page-split writes live only in the `.c` file.
