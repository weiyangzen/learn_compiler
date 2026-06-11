# Research: sources/bpf-next/drivers/gpu/drm/lima/lima_drv.c

Source group: `group-001702-f06d6836f067`
Grouped report: `Docs/researches/groups/group-001702-f06d6836f067_research.md`

## `sources/bpf-next/drivers/gpu/drm/lima/lima_drv.c`
Purpose: top-level DRM/render driver and ioctl layer for Lima. Key symbols: module parameters (`sched_timeout_ms`, `lima_heap_init_nr_pages`, `lima_max_error_tasks`, `lima_job_hang_limit`); ioctls for params, GEM create/info/submit/wait, and context create/free; file open/postclose; sysfs binary error-state export; and platform probe/remove with PM wiring. Dependencies: DRM core/ioctl helpers, GEM/VM/context/device/devfreq subsystems, platform/OF/PM runtime. Integration role: creates the DRM render node, binds per-file VM/context state, exposes user ABI, and manages driver lifetime. Risks/study notes: ioctl validation is mostly strict and simple; sysfs `error` file concatenates dump header plus saved task blobs and can be cleared by writing anything. Probe initializes the scheduler slab globally before device allocation.
