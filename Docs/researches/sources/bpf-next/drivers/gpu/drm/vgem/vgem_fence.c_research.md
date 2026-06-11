# Research: sources/bpf-next/drivers/gpu/drm/vgem/vgem_fence.c

Source group: `group-001822-e0fdd4cfdda7`
Grouped report: `Docs/researches/groups/group-001822-e0fdd4cfdda7_research.md`

## `sources/bpf-next/drivers/gpu/drm/vgem/vgem_fence.c`
- Purpose: implements vgem’s attachable software fences backed by `dma_fence`, timer expiry, and per-file IDR tracking.
- Important symbols: `struct vgem_fence`, `vgem_fence_create()`, `vgem_fence_attach_ioctl()`, `vgem_fence_signal_ioctl()`, `vgem_fence_open()/close()`, and 10-second `VGEM_FENCE_TIMEOUT`.
- Dependencies/integration: fences are attached to GEM reservation objects as read or write fences so exported dma-bufs expose synchronization to external consumers.
- Risks/study notes: attach ioctl rejects conflicting unsignaled fences via `dma_resv_test_signaled()`. Timeout auto-signals stalled fences, preventing indefinite hangs but making late user signaling return `-ETIMEDOUT`.
