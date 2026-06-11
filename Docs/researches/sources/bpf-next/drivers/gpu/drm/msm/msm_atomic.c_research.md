# Research: sources/bpf-next/drivers/gpu/drm/msm/msm_atomic.c

Source group: `group-001720-a7c14dbabc3b`
Grouped report: `Docs/researches/groups/group-001720-a7c14dbabc3b_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/msm_atomic.c`
- Purpose: MSM-specific atomic commit tail, including async single-CRTC update scheduling aligned to vblank.
- Important symbols: `vblank_get/put()`, `lock_crtcs()/unlock_crtcs()`, `can_do_async()`, `get_crtc_mask()`, `msm_atomic_commit_tail()`, and pending timer helpers built on `msm_hrtimer_work`.
- Dependencies: DRM atomic helpers, `struct msm_kms` function table (`prepare_commit`, `flush_commit`, `wait_flush`, `complete_commit`, etc.), per-CRTC commit locks, kthread workers, and tracepoints.
- Integration role: bridge between DRM atomic core and KMS-specific hardware flush/wait semantics. Async path is limited to cursor/async updates on one active CRTC with no connector or modeset changes.
- Risks: correctness depends on `pending_crtc_mask` and per-CRTC locking matching hardware capabilities. Async requests that miss the vblank-start calculation fall back to synchronous flush. This file is timing-sensitive rather than algorithmically complex.
- Study notes: follow the two paths separately: normal synchronous commit and deferred async commit via `msm_atomic_async_commit()`. The tracepoints map directly onto these phases.
