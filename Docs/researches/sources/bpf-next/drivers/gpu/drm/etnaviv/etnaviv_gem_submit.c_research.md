# Research: sources/bpf-next/drivers/gpu/drm/etnaviv/etnaviv_gem_submit.c

Source group: `group-001638-740f42d571b3`
Grouped report: `Docs/researches/groups/group-001638-740f42d571b3_research.md`

## `sources/bpf-next/drivers/gpu/drm/etnaviv/etnaviv_gem_submit.c`
Purpose: implements the `DRM_ETNAVIV_GEM_SUBMIT` ioctl path from userspace command stream to scheduled GPU job. It validates submit arguments, copies userspace arrays/stream, looks up GEM BOs under `file->table_lock`, pins/maps them into the submit MMU context, applies relocations, validates perfmon requests, locks reservation objects with ww-mutex rules, installs implicit/explicit fence dependencies, and hands the job to the DRM scheduler.
Important symbols/config: `submit_create`, `submit_lookup_objects`, `submit_lock_objects`, `submit_fence_sync`, `submit_pin_objects`, `submit_reloc`, `submit_perfmon_validate`, `submit_cleanup`, and `etnaviv_ioctl_gem_submit`; local flags `BO_LOCKED`/`BO_PINNED`; feature gates `ETNA_SUBMIT_SOFTPIN`, `ETNA_SUBMIT_NO_IMPLICIT`, `ETNA_SUBMIT_FENCE_FD_IN/OUT`. Dependencies are core DRM GEM/file APIs, `dma_resv`, `dma_fence`/`sync_file`, etnaviv MMU/cmdbuf/scheduler/perfmon helpers, and command validator logic.
Integration role: this is the main producer of `struct etnaviv_gem_submit`, the object later consumed by `etnaviv_sched_push_job()` and `etnaviv_gpu_submit()`. Risks/study notes: late `sync_file_create()` failure happens after scheduler handoff, so cleanup path intentionally differs; softpin is rejected on MMUv1 and cannot coexist with relocs; perfmon writes directly into vmap’d BO memory; lock ordering and `-EDEADLK` retry handling are central to correctness.
