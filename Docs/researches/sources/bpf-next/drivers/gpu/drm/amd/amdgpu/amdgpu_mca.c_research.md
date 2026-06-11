# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_mca.c

Source group: `group-001326-8a67abdea769`
Grouped report: `Docs/researches/groups/group-001326-8a67abdea769_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_mca.c`
Implements MCA/RAS support for machine-check style error banks: raw CE/UE counting from MCA status registers, RAS block registration for `mp0/mp1/mpio`, cache/list management for MCA bank entries, SMU callback integration, logging, and debugfs dumping. The `mca_bank_set` helpers build transient/cached linked lists of decoded entries.

Dependencies are RAS core, UMC helpers, SMU-provided `amdgpu_mca_smu_funcs`, mutex/list utilities, and debugfs. Integration role is converting firmware/SMU MCA reports into AMDGPU RAS accounting. Risks/study notes: UE bank updates are intentionally one-shot during recovery via `ue_update_flag`; cache merging duplicates entries instead of moving nodes, so large repeated error sets could grow memory use until dispatched.
