# Research: sources/bpf-next/drivers/gpu/drm/amd/display/include/dal_asic_id.h

Source group: `group-001449-0f7a1e675dc7`
Grouped report: `Docs/researches/groups/group-001449-0f7a1e675dc7_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/include/dal_asic_id.h`
- Purpose: master list of AMD display/GPU family IDs, chip revision constants, device IDs, and revision-classification macros.
- Important symbols/configuration: contains per-family revision ranges from SI through DCN4-era GC12 parts, plus helper macros such as `ASICREV_IS_DCN36`, `ASICREV_IS_DCN4`, and `ASICREV_IS_DCN401`.
- Dependencies/integration/risk/study notes: pure classification/configuration header; used to map hardware IDs to generation-specific logic elsewhere. Study note: this file is one of the few visible places where DCN3.6/DCN4.x boundary logic is formally encoded.
