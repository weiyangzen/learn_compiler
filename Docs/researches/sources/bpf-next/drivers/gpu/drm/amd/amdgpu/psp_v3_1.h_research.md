# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/psp_v3_1.h

Source group: `group-001355-f762c2e90cac`
Grouped report: `Docs/researches/groups/group-001355-f762c2e90cac_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/psp_v3_1.h`
Purpose: declaration/config header for the PSP v3.1 backend.

Important symbols/configuration: exposes alignment-related constants `PSP_DIRECTORY_TABLE_ENTRIES`, `PSP_BINARY_ALIGNMENT`, `PSP_BOOTLOADER_1_MEG_ALIGNMENT`, and `PSP_BOOTLOADER_8_MEM_ALIGNMENT`, plus `psp_v3_1_set_psp_funcs()`.

Dependencies/integration: these constants likely inform firmware layout and bootloader buffer allocation in code not shown.

Risks/study notes: unlike later version headers, this one carries actual sizing/alignment policy, so it is more than a pure declaration file.
