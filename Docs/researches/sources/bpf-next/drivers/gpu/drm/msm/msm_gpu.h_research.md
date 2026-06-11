# Research: sources/bpf-next/drivers/gpu/drm/msm/msm_gpu.h

Source group: `group-001721-b580c0d6f210`
Grouped report: `Docs/researches/groups/group-001721-b580c0d6f210_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/msm_gpu.h`
- Purpose: main shared header for MSM GPU driver state, backend hooks, submitqueue/context structures, crashstate data, ring priority mapping, and helper inlines.
- Key abstractions: `struct msm_gpu_funcs` defines generation/backend hooks for PM, submit, IRQ, recovery, VM creation, freq control, progress detection, crashstate capture, and optional debugfs/show helpers.
- Core state: `struct msm_gpu` holds MMIO/IRQ, rings, worker threads, PM resources, devfreq state, fault/crash accounting, global VM, perf counters, and capability flags like `hw_apriv` and `allow_relocs`.
- Userspace scheduling model: `struct msm_context` owns per-file VM, queue list, per-ring/per-priority scheduler entities, sysprof settings, comm/cmdline overrides, and cumulative timing; `struct msm_gpu_submitqueue` maps userspace queue IDs to ring/scheduler entities and fence ID space.
- Important helpers: `msm_context_is_vmbind()` selects VM_BIND behavior; `msm_gpu_convert_priority()` maps a flat userspace priority onto `(ring_nr, drm_sched_priority)`; `check_apriv()` conditionally adds `MSM_BO_MAP_PRIV`.
- Integration role: this header is the contract tying together submit, ringbuffer, VM, devfreq, and fault-recovery code.
- Risks/study notes: many invariants are only documented in comments; several helpers depend on external locking (`gpu->lock`, queue locks, reservation locks) rather than enforcing it.
