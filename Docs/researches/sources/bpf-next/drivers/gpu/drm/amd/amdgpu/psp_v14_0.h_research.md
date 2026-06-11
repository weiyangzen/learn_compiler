# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/psp_v14_0.h

Source group: `group-001355-f762c2e90cac`
Grouped report: `Docs/researches/groups/group-001355-f762c2e90cac_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/psp_v14_0.h`
Purpose: declaration header for the PSP v14 backend.

Important symbols/configuration: `PSP_SPIROM_UPDATE_TIMEOUT` and `psp_v14_0_set_psp_funcs()`.

Dependencies/integration: timeout feeds the SPI update path.

Risks/study notes: minimal surface, but the timeout is operationally significant.
