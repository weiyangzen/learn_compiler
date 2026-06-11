# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/mmsch_v3_0.h

Source group: `group-001352-abc599e23d42`
Grouped report: `Docs/researches/groups/group-001352-abc599e23d42_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/mmsch_v3_0.h`
Purpose: MMSCH v3.0 command/table ABI for two VCN instances. Important symbols: `MMSCH_V3_0_VCN_INSTANCES`, `mmsch_v3_0_table_info`, `mmsch_v3_0_init_header`, direct/indirect command structs, and macros that emit commands into `table_loc` while tracking `table_size`. Dependencies: includes `amdgpu_vcn.h`; macros require caller locals `size`, `size_dw`, `table_loc`, `table_size`, and predeclared command structs. Integration role: versioned format for building firmware init command streams for multi-instance VCN. Risks: macros are tightly coupled to caller naming and mutable local state; still no visible explicit setting of `command_type` in the emission macros; struct packing/bitfield assumptions matter for on-wire table layout. Study notes: this is the first header here that bakes instance multiplicity directly into the init header.
