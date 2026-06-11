# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_oa.c

Source group: `group-001840-0e26f3e08653`
Grouped report: `Docs/researches/groups/group-001840-0e26f3e08653_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_oa.c`
- Purpose: full OA/observation implementation: dynamic OA configs, OA/OAM/MERT unit discovery, privileged stream opening, sampling/query stream control, OA buffer read/poll/mmap paths, and MMIO/batch programming of metric sets.
- Important symbols/configuration: core types are `xe_oa_config`, `xe_oa_open_param`, `xe_oa_config_bo`, `xe_oa_fence`; important tables are `oa_formats[]` plus many valid-register range tables; major flows are stream open (`xe_oa_stream_open_ioctl()`), config add/remove, metric-set enable/disable, OA buffer management (`xe_oa_buffer_check_unlocked()`, `xe_oa_read()`), and OA unit initialization (`xe_oa_init_oa_units()`).
- Dependencies/integration/risks: integrates with `xe_mmio`, forcewake/runtime PM, exec queues and BB submission, DRM syncobjs, sysfs, observation ioctls, and per-platform register programming; risks are high because of exclusive-stream enforcement, privilege gating, per-generation register allowlists, delayed NOA programming fence semantics, preemption/timeslice mutation, and circular-buffer landing assumptions.
