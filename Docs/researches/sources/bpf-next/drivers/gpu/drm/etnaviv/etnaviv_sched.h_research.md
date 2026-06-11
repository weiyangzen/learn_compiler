# Research: sources/bpf-next/drivers/gpu/drm/etnaviv/etnaviv_sched.h

Source group: `group-001638-740f42d571b3`
Grouped report: `Docs/researches/groups/group-001638-740f42d571b3_research.md`

## `sources/bpf-next/drivers/gpu/drm/etnaviv/etnaviv_sched.h`
Purpose: minimal scheduler header. It provides the submit-to-sched-job cast helper and declares scheduler lifecycle/push functions.
Important symbols/config: `to_etnaviv_submit()`, `etnaviv_sched_init`, `etnaviv_sched_fini`, `etnaviv_sched_push_job`. Dependency is `drm/gpu_scheduler.h`.
Integration role: shared by submit and GPU code to avoid open-coding the container conversion. Risks/study notes: very small surface, but the `container_of` assumption means `struct etnaviv_gem_submit` layout is part of the implicit contract.
