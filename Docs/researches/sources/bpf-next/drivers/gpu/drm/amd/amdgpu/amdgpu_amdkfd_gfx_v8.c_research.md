# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gfx_v8.c

Source group: `group-001319-f489da0b73c4`
Grouped report: `Docs/researches/groups/group-001319-f489da0b73c4_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gfx_v8.c`
- Purpose: VI/GFX8 backend, structurally similar to GFX7 but with HIQ scheduler programming and Tonga-specific EOP handling.
- Important symbols/configuration: `kgd_hqd_load` programs HIQ via `RLC_CP_SCHEDULERS` when `vmid == 0`, preserves Tonga EOP registers, provides SDMA load/dump/destroy, and exports `gfx_v8_kfd2kgd`.
- Dependencies/integration: uses VI-era structs (`vi_mqd`, `vi_sdma_mqd`) and raw register headers; integrates with KFD via the same queue-load / doorbell / preemption patterns as older hardware.
- Risks/study notes: same lock-drop around `read_user_wptr` and same IQ-timer dequeue workaround as v7; Tonga erratum handling is easy to miss because EOP pointers are intentionally not rewritten there; SDMA doorbell query remains stubbed.
