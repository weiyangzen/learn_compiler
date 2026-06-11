# Research: sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_mqd_manager_v11.c

Source group: `group-001371-2afa3426d688`
Grouped report: `Docs/researches/groups/group-001371-2afa3426d688_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_mqd_manager_v11.c`
- Purpose: GFX11 MQD manager with expanded SE masks, debug workaround toggles, and MES-aware SDMA allocation behavior.
- Important symbols: `update_cu_mask` with `UPDATE_FLAG_DBG_WA_*`, `mqd_manager_init_v11`, `init_mqd`, `update_mqd_sdma`, `get_wave_state`.
- Dependencies: GFX11 register definitions, atomics-capability query (`amdgpu_amdkfd_have_atomics_support`), MES shared-resource flag.
- Integration role: programs GFX11 compute/SDMA MQDs and exposes them through the common `mqd_manager` interface used by queue management.
- Risks: debug workaround path overwrites all CU masks with coarse `0xffff/0xffffffff` values; SDMA MQD allocation path switches allocator/free functions when MES is enabled, so caller assumptions about backing memory type matter.
- Study notes: GFX11 sets `cp_hqd_hq_status0` bit 29 when PCIe atomics are supported; SDMA polling adds `F32_WPTR_POLL_ENABLE`.
