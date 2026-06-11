# Research: sources/bpf-next/drivers/gpu/drm/imagination/pvr_rogue_fwif_dev_info.h

Source group: `group-001699-e34e595d1199`
Grouped report: `Docs/researches/groups/group-001699-e34e595d1199_research.md`

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_rogue_fwif_dev_info.h`
- Purpose: enumerates firmware-visible BRN, ERN, and feature indices.
- Important symbols: three anonymous enums listing `PVR_FW_HAS_BRN_*`, `PVR_FW_HAS_ERN_*`, and `PVR_FW_HAS_FEATURE_*`, each ending with a `*_MAX` sentinel.
- Dependencies/integration: standalone manifest of index positions, likely used as array/bitset selectors elsewhere rather than as masks here.
- Risks/study notes: ordering is the ABI here; inserting/reordering values would change index semantics. Feature names expose what capability branches the rest of the FWIF/client headers are designed around.
