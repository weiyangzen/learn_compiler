# Research: sources/bpf-next/drivers/gpu/drm/lima/lima_devfreq.h

Source group: `group-001702-f06d6836f067`
Grouped report: `Docs/researches/groups/group-001702-f06d6836f067_research.md`

## `sources/bpf-next/drivers/gpu/drm/lima/lima_devfreq.h`
Purpose: shared DVFS state definition. Important symbols: `struct lima_devfreq` fields for `devfreq`, cooling, governor data, accumulated busy/idle times, `busy_count`, and spinlock. Integration role: embedded in `struct lima_device` and mutated from interrupts/scheduler paths. Study note: the comment clearly identifies concurrency-sensitive fields.
