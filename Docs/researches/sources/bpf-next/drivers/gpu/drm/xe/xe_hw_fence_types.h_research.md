# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_hw_fence_types.h

Source group: `group-001838-c521ed12b5f3`
Grouped report: `Docs/researches/groups/group-001838-c521ed12b5f3_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_hw_fence_types.h`
- Purpose: type definitions for hardware-fence IRQ state, context, and fence objects.
- Important symbols/configuration: `struct xe_hw_fence_irq` holds lock, irq_work, pending list, enabled flag; `MAX_FENCE_NAME_LEN`; `struct xe_hw_fence_ctx` stores GT, IRQ, dma-fence context, and next seqno; `struct xe_hw_fence` embeds `dma_fence`, device, name, seqno map, and pending-list link.
- Dependencies/integration: shared by `xe_hw_fence.c` and engine/scheduler code.
- Study notes: one `xe_hw_fence_irq` exists per engine class, so completion scanning is class-scoped rather than per-engine.
