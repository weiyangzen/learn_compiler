# Research: sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_mqd_manager_v12.c

Source group: `group-001371-2afa3426d688`
Grouped report: `Docs/researches/groups/group-001371-2afa3426d688_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_mqd_manager_v12.c`
- Purpose: GFX12 MQD manager, structurally similar to v11 but with updated register names and user-context-save header format.
- Important symbols: `mqd_manager_init_v12`, `init_mqd`, `update_mqd`, `get_wave_state`, `update_mqd_sdma`.
- Dependencies: GFX12 masks, generic AMDKFD queue callbacks, shared stride/alignment helpers.
- Integration role: configures compute/HIQ/DIQ/SDMA queue descriptors for GFX12 hardware and feeds queue state back to debugger/checkpoint paths.
- Risks: no checkpoint/restore callbacks are provided for compute/SDMA here, unlike several earlier generations; consumers must not assume they exist.
- Study notes: `get_wave_state` now writes `struct mqd_user_context_save_area_header` directly rather than the older nested `kfd_context_save_area_header.wave_state` shape.
