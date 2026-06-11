# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/soc15.h

Source group: `group-001360-c62ba804c705`
Grouped report: `Docs/researches/groups/group-001360-c62ba804c705_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/soc15.h`
- Purpose: public declarations and lightweight data-model header for the soc15 support layer.
- Important symbols/configuration: `struct soc15_reg_golden`, `struct soc15_reg_rlcg`, `struct soc15_reg`, `struct soc15_reg_entry`, `struct soc15_allowed_register_entry`, `struct soc15_ras_field_entry`, plus helper macros like `SOC15_REG_ENTRY`, `SOC15_REG_GOLDEN_VALUE`, `SOC15_REG_ENTRY_OFFSET`.
- Dependencies: includes NBIO family headers and `amdgpu_reg_state.h`; assumes `adev->reg_offset[...]` layout used by the macros.
- Integration role: provides the common register-descriptor types used by register programming, safe-read allowlists, RAS decoding, and reg-state dumping across soc15/soc21/soc24 code.
- Risks: macro APIs depend on the calling scope having `adev`; misuse can silently compute wrong register offsets. The overloaded `instance` naming in `soc15_reg_entry` vs `inst` elsewhere is easy to confuse.
- Study notes: `SOC15_REG_ENTRY` and `SOC15_REG_ENTRY_OFFSET[_INST]` are the bridge between generated register constants and runtime MMIO base tables.
