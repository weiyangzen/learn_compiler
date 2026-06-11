# Research: sources/bpf-next/drivers/gpu/drm/drm_vblank_work.c

Source group: `group-001637-8db63a203b93`
Grouped report: `Docs/researches/groups/group-001637-8db63a203b93_research.md`

## `sources/bpf-next/drivers/gpu/drm/drm_vblank_work.c`
- Purpose: deferred work facility keyed to a target vblank count, using RT-priority kthread workers for timing-sensitive display programming.
- Important symbols/configuration: `drm_vblank_work_schedule()`, `drm_vblank_work_cancel_sync()`, `drm_vblank_work_flush()`, `drm_vblank_work_flush_all()`, `drm_vblank_work_init()`, `drm_vblank_worker_init()`, plus internal handlers `drm_handle_vblank_works()` and `drm_vblank_cancel_pending_works()`.
- Dependencies: per-CRTC worker state in `struct drm_vblank_crtc`, vblank refs via `drm_vblank_get/put()`, kernel kthread work API, `event_lock` synchronization.
- Integration role: lets drivers queue work to execute after a specific vblank while preserving the vblank interrupt enable lifetime automatically.
- Risks: rescheduling/cancel paths are subtle; `work->cancelling`, `pending_work` list state, and queued worker execution can race. Cancellation while interrupts are being disabled is explicitly handled.
- Study notes: read together with `drm_handle_vblank()` in `drm_vblank.c`, since delivery of pending work happens directly from the vblank event path.
