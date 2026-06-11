# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/smuio_v13_0_3.c

Source group: `group-001359-051dd6eeafd2`
Grouped report: `Docs/researches/groups/group-001359-051dd6eeafd2_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/smuio_v13_0_3.c`
Purpose: lighter SMUIO v13.0.3 specialization focused on die/socket/package-type queries.  
Important symbols/configuration: `smuio_v13_0_3_get_die_id()`, `get_socket_id()`, `get_pkg_type()`, with `PKG_TYPE_MASK` used to map to CEM/OAM/APU/UNKNOWN.  
Dependencies/integration role: version-specific function table `smuio_v13_0_3_funcs` for consumers that only need topology/package metadata.  
Risks/study notes: unlike other SMUIO variants, this one exposes no ROM offset or clock-gating helpers, so callers must tolerate a narrower capability table.
