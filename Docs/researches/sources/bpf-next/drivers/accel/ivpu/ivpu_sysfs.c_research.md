# Research: sources/bpf-next/drivers/accel/ivpu/ivpu_sysfs.c

Source group: `group-001014-f382bbd3799d`
Grouped report: `Docs/researches/groups/group-001014-f382bbd3799d_research.md`

## `sources/bpf-next/drivers/accel/ivpu/ivpu_sysfs.c`
- Purpose: exports read-only device metrics through sysfs: accumulated busy time, current resident memory usage, scheduling mode, and DPU max/current frequency.
- Important symbols: `npu_busy_time_us_show()` uses `submitted_jobs_xa` plus `busy_start_ts/busy_time`; `npu_memory_utilization_show()` sums resident BO sizes; `sched_mode_show()` maps FW mode to `"HW"`/`"OS"`; `ivpu_sysfs_init()` installs the attribute group.
- Dependencies: BO residency helpers, FW state, HW frequency accessors, runtime PM for conditional current-frequency reads.
- Integration role: observability surface for userspace tooling without new ioctls.
- Risks: busy-time read holds `submitted_jobs_lock`, and the doc warns about frequent polling; memory utilization includes only resident BOs, not all allocations.
- Study notes: attribute docs are inline kernel-doc style and clarify intended semantics and polling expectations.
