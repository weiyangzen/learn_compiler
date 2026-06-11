# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubbub/dcn301/dcn301_hubbub.h

Source group: `group-001423-680a923c5e7c`
Grouped report: `Docs/researches/groups/group-001423-680a923c5e7c_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubbub/dcn301/dcn301_hubbub.h`
- Purpose: DCN301-specific register/mask declaration header layered on DCN30.
- Important symbols/configuration: `HUBBUB_REG_LIST_DCN301` appends `HUBBUB_HVM_REG_LIST()` to the DCN30 register set. `HUBBUB_MASK_SH_LIST_DCN301` adds HOSTVM/rIOMMU and HVM clock/power fields (`HOSTVM_INIT_REQ`, `HOSTVM_PREFETCH_REQ`, `RIOMMU_ACTIVE`, `HOSTVM_PREFETCH_DONE`, etc.).
- Dependencies: includes `dcn30/dcn30_hubbub.h`, so it inherits all DCN30 register and function declarations.
- Integration role: enables DCN301 builds to describe additional host-VM register programming used by shared initialization code.
- Risks/study notes: almost entirely declarative; the main thing to track is that DCN301 introduces HVM-facing fields without adding its own functional implementation beyond construction.
