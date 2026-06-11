# Research: sources/bpf-next/include/drm/drm_vblank.h

Source group: `group-003719-23af9e01354c`
Grouped report: `Docs/researches/groups/group-003719-23af9e01354c_research.md`

## `sources/bpf-next/include/drm/drm_vblank.h`
Purpose: full DRM vblank tracking API and per-CRTC state model. Important symbols: `drm_pending_vblank_event`, `drm_vblank_crtc_config`, `drm_vblank_crtc_timer`, `drm_vblank_crtc`, and a large API set for counts, timestamps, enabling/disabling, waitqueues, timers, and helper timestamp calculation. Dependencies: seqlocks, hrtimers, timers, kthreads, DRM file/event/CRTC/mode types. Integration role: core infrastructure for frame sequencing, page-flip/sequence events, vblank refcounting, wraparound handling, and timestamp estimation; risks are concurrency around `count/time`, correct enable/disable pairing across modesets, and hardware-counter vs timestamp fallback accuracy. Study notes: this is one of the central DRM timing headers; the comments on `count`, `max_vblank_count`, and `inmodeset` are especially important.
