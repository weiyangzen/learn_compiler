# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_mes.c

Source group: `group-001326-8a67abdea769`
Grouped report: `Docs/researches/groups/group-001326-8a67abdea769_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_mes.c`
Implements common MES support: doorbell allocation, event-log BO setup, scheduler/query WB slots, queue/HQD masks, suspend/resume-all, legacy queue map/unmap/reset, hung-queue detection, register misc ops, HDP flush, shader debugger controls, firmware loading, and enforce-isolation updates. It is the core control plane for MES-managed scheduling.

Dependencies include WB management, BO allocation, firmware loading, doorbells, ring metadata, GFX/SDMA topology, and backend `amdgpu_mes_funcs`. Integration role is to centralize all generic MES resource management before ASIC-specific command emitters take over. Risks/study notes: lock discipline is critical because `amdgpu_mes_lock()` disables reclaim; hung-queue detection depends on firmware populating a shared GTT array; firmware naming has multiple fallback paths across generations and unified MES mode.
