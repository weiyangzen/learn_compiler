# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/psp_v10_0.h

Source group: `group-001355-f762c2e90cac`
Grouped report: `Docs/researches/groups/group-001355-f762c2e90cac_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/psp_v10_0.h`
Purpose: tiny declaration header for the v10 PSP backend.

Important symbols/configuration: only exposes `psp_v10_0_set_psp_funcs(struct psp_context *psp)` and includes `amdgpu_psp.h`.

Dependencies/integration: compile-time entry point for whatever IP-selection logic chooses the v10 backend.

Risks/study notes: no local constants or version guards here; all behavioral detail lives in the `.c` file.
