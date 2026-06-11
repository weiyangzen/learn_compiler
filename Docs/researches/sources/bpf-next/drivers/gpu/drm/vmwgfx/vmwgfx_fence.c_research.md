# Research: sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_fence.c

Source group: `group-001827-4933dfd1505d`
Grouped report: `Docs/researches/groups/group-001827-4933dfd1505d_research.md`

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_fence.c`
- Purpose: implementation of vmwgfx fence objects on top of `dma_fence`, including kernel fences, user-visible fence handles, fence wait/signaled ioctls, and DRM event delivery on fence completion.
- Important symbols/configuration: `vmw_fence_manager` owns the ordered `fence_list`, lock, FIFO-down state, and a `dma_fence` context; `vmw_fence_obj` instances are initialized by `vmw_fence_obj_init()` and inserted into the ordered list; `VMW_FENCE_WRAP` defines wrap-safe sequence comparisons; `vmw_event_fence_action` is the async callback wrapper for event signaling and timestamp capture.
- Dependencies: depends on hardware seqno reads (`vmw_fence_read()`), interrupt waiter management (`vmw_seqno_waiter_add/remove()` from IRQ code), TTM base-object lifetime/handles, DRM event reservation/send APIs, and generic `dma_fence` callback/wait helpers.
- Integration role: fences are created after execbuf/KMS submissions, tracked until the device seqno passes, then signaled either by IRQ-driven updates or fallback polling. The file also exposes user ABI for wait/signaled/unref/event ioctls and creates fence handles tied to `drm_file`.
- Risks: ordering assumptions matter because `fence_list` is scanned from oldest to newest and signaled until a not-yet-passed seqno is found; incorrect seqno wrap handling would corrupt completion semantics; deletion of unsignaled fences is tolerated but unusual; event callbacks run in atomic context and must not touch sleeping paths.
- Study notes: the critical control flow is `vmw_fence_create()`/`vmw_user_fence_create()` -> insertion in `fence_list` -> `vmw_fences_update()`/`__vmw_fences_update()` on IRQ or polling -> `dma_fence_signal_locked()`. User/event paths layer on top rather than changing core sequencing.
