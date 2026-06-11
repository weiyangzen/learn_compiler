# Research: sources/bpf-next/drivers/gpu/drm/v3d/v3d_sysfs.c

Source group: `group-001818-7021af5fd27a`
Grouped report: `Docs/researches/groups/group-001818-7021af5fd27a_research.md`

## `sources/bpf-next/drivers/gpu/drm/v3d/v3d_sysfs.c`
- Purpose: exposes queue runtime statistics through a sysfs attribute `gpu_stats`.
- Important symbols: `gpu_stats_show`, `DEVICE_ATTR_RO(gpu_stats)`, attribute group `v3d_sysfs_attr_group`, init/destroy helpers `v3d_sysfs_init` and `v3d_sysfs_destroy`.
- Dependencies/configuration: uses `local_clock()` for the read timestamp, `v3d_get_stats()` to snapshot seqcount-protected queue stats, and `v3d_queue_to_string()` plus `V3D_MAX_QUEUES` for iteration.
- Integration role: user-visible observability surface for the stats maintained in `v3d_sched.c`; each line reports queue name, sample timestamp, jobs completed, and accumulated runtime.
- Risks: sysfs output is a sampled view, not atomic across all queues; meaning of timestamp/runtime is raw nanoseconds from `local_clock()`, so interpretation is driver-internal rather than wall-clock.
- Study notes: output format is tab-separated with a header row; only read-only exposure is implemented here.
