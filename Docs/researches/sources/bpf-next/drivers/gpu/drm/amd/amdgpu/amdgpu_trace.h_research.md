# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_trace.h

Source group: `group-001329-13893e3019c1`
Grouped report: `Docs/researches/groups/group-001329-13893e3019c1_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_trace.h`
Purpose: defines AMDGPU tracepoints for register access, interrupts, BO lifecycle, CS submission, scheduling, VM operations, PASID allocation, isolation, cleaner shaders, and reset register dumps. Important symbols are the `TRACE_EVENT`/`DEFINE_EVENT` blocks such as `amdgpu_device_{rreg,wreg}`, `amdgpu_cs`, `amdgpu_sched_run_job`, `amdgpu_vm_*`, `amdgpu_bo_move`, `amdgpu_ib_pipe_sync`, and `amdgpu_reset_reg_dumps`. Dependencies/integration: relies on Linux tracepoint infrastructure and pulls in many AMDGPU types (`amdgpu_job`, `amdgpu_vm`, `amdgpu_iv_entry`, `amdgpu_bo_va_mapping`, etc.); the generic register helpers explicitly emit the register trace events. Risks/study notes: this header is trace-ABI-like, so field names and print formats matter; `TRACE_INCLUDE_PATH` is set for out-of-line generation in `amdgpu_trace_points.c`.
