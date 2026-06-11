# Research: sources/bpf-next/drivers/gpu/drm/v3d/v3d_regs.h

Source group: `group-001817-149085429c3c`
Grouped report: `Docs/researches/groups/group-001817-149085429c3c_research.md`

## `sources/bpf-next/drivers/gpu/drm/v3d/v3d_regs.h`
- Purpose: authoritative register/bitfield map and field helper macros for V3D generations.
- Key symbols: `V3D_SET_FIELD`, `V3D_SET_FIELD_VER`, `V3D_GET_FIELD`, plus extensive HUB/MMU/CORE/TFU/CSD/GMP/SMS register definitions.
- Dependencies/integration: every MMIO-heavy V3D file relies on these macros/constants.
- Risks: version-parameterized macros are pervasive and easy to misuse; one macro (`V3D_GMP_CFG_PGCRSEN BIT()`) appears incomplete in the visible text and is worth verifying before reuse.
