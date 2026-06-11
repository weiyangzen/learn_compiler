# Research: sources/bpf-next/drivers/gpu/drm/amd/ras/ras_mgr/amdgpu_ras_nbio_v7_9.h

Source group: `group-001608-bce0a60e4778`
Grouped report: `Docs/researches/groups/group-001608-bce0a60e4778_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/ras/ras_mgr/amdgpu_ras_nbio_v7_9.h`
Purpose: header exporting NBIO v7.9 RAS backend registration data.

Important symbols/configuration:
- Exports `amdgpu_ras_nbio_sys_func_v7_9`.

Dependencies:
- Relies on `struct ras_nbio_sys_func` from included contexts.

Integration role:
- Selected by manager init for NBIO 7.9.x devices.

Risks:
- None in the header itself.

Study notes:
- Minimal backend declaration.
