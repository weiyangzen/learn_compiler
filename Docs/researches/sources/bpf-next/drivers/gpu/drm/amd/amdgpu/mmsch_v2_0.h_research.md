# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/mmsch_v2_0.h

Source group: `group-001352-abc599e23d42`
Grouped report: `Docs/researches/groups/group-001352-abc599e23d42_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/mmsch_v2_0.h`
Purpose: MMSCH v2.0 register list plus init-table/command definitions. Important symbols: large `mmMMSCH_*` register-offset macro block for the scheduler block; `MMSCH_VERSION_MAJOR/MINOR`; `mmsch_v2_0_init_header` for a single VCN table; v2 command structs and insert helpers/macros mirroring v1. Dependencies: same implicit macro-local variables as v1; register constants are tooling/build-time dependencies for any code touching MMSCH HW. Integration role: both hardware register map and firmware command ABI. Risks: mixed responsibilities make the header bulky; direct macros still depend on hidden caller context; as with v1, command type fields are not assigned in the helper bodies visible here. Study notes: compared with v1, the init header is simplified around `vcn_*` fields and the register map is much more explicit.
