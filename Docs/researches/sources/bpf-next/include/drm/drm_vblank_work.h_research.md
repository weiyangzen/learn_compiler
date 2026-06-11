# Research: sources/bpf-next/include/drm/drm_vblank_work.h

Source group: `group-003719-23af9e01354c`
Grouped report: `Docs/researches/groups/group-003719-23af9e01354c_research.md`

## `sources/bpf-next/include/drm/drm_vblank_work.h`
Purpose: delayed work abstraction that runs after a target vblank, outside IRQ context but at realtime priority. Important symbols: `drm_vblank_work`, `to_drm_vblank_work`, schedule/init/cancel/flush helpers. Dependencies: kthread work and `drm_vblank_crtc`. Integration role: supports work that must be synchronized to future vblanks without running in interrupt context; risks are cancellation/rescheduling races and correct target-count calculation with `nextonmiss`. Study notes: useful when reading drivers doing deferred scanout/vblank-synchronized programming.
