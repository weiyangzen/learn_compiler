# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_fru_eeprom.h

Source group: `group-001324-5df64c7cee37`
Grouped report: `Docs/researches/groups/group-001324-5df64c7cee37_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_fru_eeprom.h`
- Purpose: FRU EEPROM public types and function declarations.
- Important symbols/config: `AMDGPU_PRODUCT_NAME_LEN` and `struct amdgpu_fru_info` define the stored sysfs-facing strings.
- Integration role: declares `amdgpu_fru_get_product_info()`, `amdgpu_fru_sysfs_init()`, and `amdgpu_fru_sysfs_fini()`.
- Risks/study notes: fixed-size string buffers constrain copied FRU fields; callers rely on the `.c` file to NUL-terminate safely.
