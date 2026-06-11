# Research: sources/bpf-next/drivers/gpu/drm/etnaviv/etnaviv_gpu.c

Source group: `group-001638-740f42d571b3`
Grouped report: `Docs/researches/groups/group-001638-740f42d571b3_research.md`

## `sources/bpf-next/drivers/gpu/drm/etnaviv/etnaviv_gpu.c`
Purpose: owns etnaviv GPU lifecycle, hardware identification, reset/init, runtime PM, IRQ/fence/event handling, hang recovery, thermal frequency scaling, and platform/component binding. It translates raw registers into `gpu->identity`, sets hardware quirks/workarounds, starts the FE idle loop, submits and retires GPU events, and exposes debugfs status.
Important symbols/config: `etnaviv_gpu_get_param`, `etnaviv_hw_identify`, `etnaviv_hw_specs`, `etnaviv_hw_reset`, `etnaviv_gpu_hw_init`, `etnaviv_gpu_init`, `etnaviv_gpu_submit`, `irq_handler`, `etnaviv_gpu_recover_hang`, runtime PM callbacks, and the custom `etnaviv_fence` implementation. Dependencies include generated register headers (`common.xml.h`, `state*.xml.h`), MMU restore/config helpers, cmdbuf construction, scheduler APIs, perfmon sync points, Linux clocks/reset/thermal/runtime PM, and xarray for user fence lookup.
Integration role: central execution engine for all etnaviv submits; scheduler backend calls eventually land here, and IRQs/events complete fences used by GEM and userspace wait ioctls. Risks/study notes: many model/revision-specific hacks are embedded here, so identity/clock-gating changes are high regression risk; `event_free()` calls `pm_runtime_put_autosuspend()`, so event accounting and IRQ ordering matter; sync-point work restarts FE after sideband perfmon operations to avoid IRQ/worker races.
