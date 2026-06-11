# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_mes_ctx.h

Source group: `group-001326-8a67abdea769`
Grouped report: `Docs/researches/groups/group-001326-8a67abdea769_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_mes_ctx.h`
Defines the in-memory layout of MES context metadata used for GFX, compute, and SDMA rings, including ring buffers, CSA/shadow-like areas, WB slots, and IB test space. It also defines `amdgpu_mes_ctx_data` metadata BO tracking and gang-ID storage per HW IP.

Integration role is structural: other code can allocate/program a context BO knowing precise offsets and sizes. Risks/study notes: this header encodes fixed layout assumptions (`PAGE_SIZE * 4` rings, 256-DW IB test area, exact max ring counts), so backend firmware and host-side emit paths must stay consistent; `AMDGPU_FENCE_MES_QUEUE_FLAG` macros are duplicated verbatim.
