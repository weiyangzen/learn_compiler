# Research: sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_fence.h

Source group: `group-001827-4933dfd1505d`
Grouped report: `Docs/researches/groups/group-001827-4933dfd1505d_research.md`

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_fence.h`
- Purpose: public fence interface for the vmwgfx driver, exposing the fence object shape, timeout constant, inline ref/unref helpers, and fence-related ioctl/manager entry points.
- Important symbols/configuration: `VMW_FENCE_WAIT_TIMEOUT` is the common 5*HZ timeout; `struct vmw_fence_obj` embeds `struct dma_fence`, a waiter-tracking bit, a list node, and a destroy callback; inline `vmw_fence_obj_reference()`/`vmw_fence_obj_unreference()` standardize refcounting.
- Dependencies: pulls in `dma-fence` headers and forward-declares DRM/vmwgfx types so other vmwgfx modules can use fences without including implementation details.
- Integration role: used by execbuf, KMS, IRQ, and ioctl code as the shared contract for fence creation, waiting, event queueing, and manager lifecycle.
- Risks: include guard is incomplete in the visible snippet (`#ifndef _VMWGFX_FENCE_H_` without a matching `#define`), which is worth verifying in the real tree because it can permit multiple inclusion. Also note the declaration typo `filee_priv` in `vmw_event_fence_action_queue()`, though parameter names do not affect ABI.
- Study notes: this header is thin; the main value is identifying which subsystems call into fence management and which operations are intentionally inline vs centralized in `vmwgfx_fence.c`.
