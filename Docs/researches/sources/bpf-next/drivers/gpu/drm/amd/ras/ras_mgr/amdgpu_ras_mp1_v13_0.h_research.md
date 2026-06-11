# Research: sources/bpf-next/drivers/gpu/drm/amd/ras/ras_mgr/amdgpu_ras_mp1_v13_0.h

Source group: `group-001608-bce0a60e4778`
Grouped report: `Docs/researches/groups/group-001608-bce0a60e4778_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/ras/ras_mgr/amdgpu_ras_mp1_v13_0.h`
Purpose: header exporting the MP1 v13.0 rascore backend descriptor.

Important symbols/configuration:
- Exports `amdgpu_ras_mp1_sys_func_v13_0`.

Dependencies:
- Includes `ras.h`.

Integration role:
- Used by manager config init to select the correct MP1 backend.

Risks:
- None in the header itself.

Study notes:
- Pure registration header.
