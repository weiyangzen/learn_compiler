# Research: sources/bpf-next/drivers/gpu/drm/imagination/pvr_rogue_fwif_common.h

Source group: `group-001699-e34e595d1199`
Grouped report: `Docs/researches/groups/group-001699-e34e595d1199_research.md`

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_rogue_fwif_common.h`
- Purpose: small common FWIF utility header for alignment rules, DM numbering, GPU util states, and a register-programmer write cap.
- Important symbols: `PVR_FW_ALIGNMENT_LSB`, `PVR_FW_STRUCT_SIZE_ASSERT`, DM IDs (`PVR_FWIF_DM_GP` through `PVR_FWIF_DM_GEOM4`), `PVR_FWIF_DM_MAX`, GPU util state constants, and `PVR_MAX_NUM_REGISTER_PROGRAMMER_WRITES`.
- Dependencies/integration: only includes `linux/build_bug.h`; consumed broadly by FWIF headers to keep shared numbering and alignment checks consistent.
- Risks/study notes: DM numbering includes aliasing of `PVR_FWIF_DM_2D` and `PVR_FWIF_DM_TDM` to the same value based on hardware feature presence, so readers need to interpret DM 1 in feature context.
