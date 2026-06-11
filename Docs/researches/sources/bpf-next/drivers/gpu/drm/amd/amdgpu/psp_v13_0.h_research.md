# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/psp_v13_0.h

Source group: `group-001355-f762c2e90cac`
Grouped report: `Docs/researches/groups/group-001355-f762c2e90cac_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/psp_v13_0.h`
Purpose: declaration header for the PSP v13 backend plus one timeout constant.

Important symbols/configuration: `PSP_SPIROM_UPDATE_TIMEOUT` is set to 60 seconds, and `psp_v13_0_set_psp_funcs()` is declared.

Dependencies/integration: timeout is consumed by the SPI ROM update path in `psp_v13_0.c`.

Risks/study notes: the timeout is part of operational behavior, not just compile-time decoration.
