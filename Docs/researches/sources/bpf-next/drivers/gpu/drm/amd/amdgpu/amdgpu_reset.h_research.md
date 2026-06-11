# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_reset.h

Source group: `group-001329-13893e3019c1`
Grouped report: `Docs/researches/groups/group-001329-13893e3019c1_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_reset.h`
Purpose: declares the reset framework types, reset sources/flags, per-device reset controller hooks, and reset-domain synchronization objects. Important symbols are `struct amdgpu_reset_context`, `struct amdgpu_reset_handler`, `struct amdgpu_reset_control`, `struct amdgpu_reset_domain`, `for_each_handler`, and inline helpers for refcounting, queueing reset-domain work, DPC status, and reset-pending checks. Integration role: this is the control-plane API that lets ASIC code register reset strategies while generic code coordinates locking and recovery state. Study note: `amdgpu_reset_domain_schedule` and `amdgpu_reset_pending` show the intended workqueue/`rw_semaphore` model; `amdgpu_reset_set_dpc_status` also toggles `adev->no_hw_access`, which affects many low-level paths.
