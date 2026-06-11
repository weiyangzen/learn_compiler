# Research: sources/bpf-next/drivers/gpu/drm/panfrost/panfrost_job.h

Source group: `group-001767-5e8bc015f06c`
Grouped report: `Docs/researches/groups/group-001767-5e8bc015f06c_research.md`

## `sources/bpf-next/drivers/gpu/drm/panfrost/panfrost_job.h`
- Purpose: Job-layer types and APIs.
- Important symbols/config: `struct panfrost_job` carries scheduler job, MMU/context refs, job chain pointer, BO mappings, completion fences, and optional profiling data; `NUM_JOB_SLOTS` is 3; `struct panfrost_jm_ctx` wraps one scheduler entity per slot.
- Dependencies/integration/risks/study: this header defines the data flow between ioctl submission, scheduler backend, IRQ completion, and reset handling.
