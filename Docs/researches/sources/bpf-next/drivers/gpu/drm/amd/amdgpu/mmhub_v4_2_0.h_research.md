# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/mmhub_v4_2_0.h

Source group: `group-001352-abc599e23d42`
Grouped report: `Docs/researches/groups/group-001352-abc599e23d42_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/mmhub_v4_2_0.h`
Purpose: exports `mmhub_v4_2_0_funcs`. Integration role: public handle for the main ops table; XCP hooks are defined only in the `.c`. Study note: header does not expose `mmhub_v4_2_0_xcp_funcs`, so consumers likely get that symbol through other declarations.
