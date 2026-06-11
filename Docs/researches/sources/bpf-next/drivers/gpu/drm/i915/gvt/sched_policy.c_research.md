# Research: sources/bpf-next/drivers/gpu/drm/i915/gvt/sched_policy.c

Source group: `group-001687-8ac20433e6e2`
Grouped report: `Docs/researches/groups/group-001687-8ac20433e6e2_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gvt/sched_policy.c`
Purpose: implements the GVT vGPU scheduling policy, a timer-driven fair-ish time-slice scheduler with temporary startup priority and per-vGPU weighted shares.

Important symbols/configuration: `struct vgpu_sched_data`, `struct gvt_sched_data`, `intel_gvt_schedule()`, `intel_vgpu_start_schedule()`, `intel_vgpu_stop_schedule()`, `intel_gvt_kick_schedule()`. Policy constants: `GVT_DEFAULT_TIME_SLICE` = 1 ms, `GVT_SCHED_VGPU_PRI_TIME` = 2 s, time-slice rebalance every `GVT_TS_BALANCE_PERIOD_MS` = 100 ms over `GVT_TS_BALANCE_STAGE_NUM` stages.

Dependencies/integration: consumes workload queues, scheduler state (`current_vgpu`, `next_vgpu`, `current_workload`, `engine_owner`), service requests from the thread in `kvmgt.c`, and MMIO context switching via `intel_gvt_switch_mmio()` when stopping a vGPU. Uses `sched_lock` for global policy state.

Risks: fairness is approximate and depends on periodic debt carry-over in `left_ts`; starvation/latency behavior under skewed workloads deserves scrutiny. `find_busy_vgpu()` uses LRU plus temporary priority, not deep workload metrics. Stopping a scheduled vGPU mutates both scheduler pointers and engine ownership under mixed mutex/spinlock/runtime-PM contexts.

Study notes: the scheduler chooses a vGPU only when there is pending workload; otherwise it can schedule the idle vGPU. The key separation is policy decision here vs actual workload dispatch elsewhere.
