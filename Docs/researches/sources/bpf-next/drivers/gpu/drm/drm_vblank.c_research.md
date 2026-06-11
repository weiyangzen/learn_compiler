# Research: sources/bpf-next/drivers/gpu/drm/drm_vblank.c

Source group: `group-001637-8db63a203b93`
Grouped report: `Docs/researches/groups/group-001637-8db63a203b93_research.md`

## `sources/bpf-next/drivers/gpu/drm/drm_vblank.c`
- Purpose: core DRM vertical-blanking implementation. It owns vblank counters, timestamps, enable/disable refcounting, event delivery, wait ioctls, and timer-backed fallback behavior when hardware IRQs are absent.
- Important symbols/configuration: module params `vblankoffdelay` and `timestamp_precision_usec`; per-CRTC state in `struct drm_vblank_crtc`; counter/timestamp update path `store_vblank()`, `drm_update_vblank_count()`, `drm_vblank_count_and_time()`; public lifecycle APIs `drm_vblank_init()`, `drm_crtc_vblank_on/off/reset/restore()`, `drm_crtc_handle_vblank()`, `drm_crtc_vblank_get/put()`.
- Dependencies: driver hooks in `drm_crtc_funcs` (`enable_vblank`, `disable_vblank`, `get_vblank_counter`, `get_vblank_timestamp`) and helper hook `get_scanout_position`; internal worker/timer support from `drm_vblank_work.*`; DRM event, modeset, and trace infrastructure.
- Integration role: this is the synchronization backbone for pageflip/vblank UAPI and for atomic helpers. Drivers either supply real IRQ/timestamp support or use the timer path via `drm_crtc_vblank_start_timer()`/`cancel_timer()`.
- Risks: concurrency is central here. Correctness depends on strict lock ordering across `event_lock`, `vbl_lock`, and `vblank_time_lock`; stale or racy hardware counters can create jumps, so the code clamps/filters several cases. Event arming is explicitly unsafe if hardware can commit state before/after `drm_crtc_arm_vblank_event()`.
- Study notes: focus on the state machine around `enabled`, `refcount`, `inmodeset`, and `disable_immediate`; the UAPI paths are `drm_wait_vblank_ioctl()`, `drm_crtc_get_sequence_ioctl()`, and `drm_crtc_queue_sequence_ioctl()`.
