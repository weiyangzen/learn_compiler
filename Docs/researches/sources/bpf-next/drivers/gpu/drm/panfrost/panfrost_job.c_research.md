# Research: sources/bpf-next/drivers/gpu/drm/panfrost/panfrost_job.c

Source group: `group-001767-5e8bc015f06c`
Grouped report: `Docs/researches/groups/group-001767-5e8bc015f06c_research.md`

## `sources/bpf-next/drivers/gpu/drm/panfrost/panfrost_job.c`
- Purpose: Job Manager scheduling/execution/reset layer, bridging DRM scheduler entities to Mali job slots, fences, IRQ completion, timeouts, and per-file JM contexts.
- Important symbols/config: `panfrost_job_hw_submit()` acquires runtime PM + MMU AS, records devfreq busy state, writes job chain/config/affinity, and starts hardware; `panfrost_jm_handle_irq()` dequeues done/failed jobs with two-subslot awareness; `panfrost_reset()` stops schedulers, soft-stops/cancels hardware jobs, balances PM/devfreq/cycle counters, resets the device, and resubmits survivors.
- Dependencies/integration/risks/study: most concurrency-heavy file in the subset, tied to GEM reservations, MMU AS refs, PM runtime, devfreq, coredump, and DRM scheduler; main risks are race-prone reset/IRQ paths, balanced fence/refcount cleanup, and job-slot semantics when jobchain disambiguation is absent.
