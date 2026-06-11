# Research: sources/bpf-next/drivers/gpu/drm/v3d/v3d_irq.c

Source group: `group-001817-149085429c3c`
Grouped report: `Docs/researches/groups/group-001817-149085429c3c_research.md`

## `sources/bpf-next/drivers/gpu/drm/v3d/v3d_irq.c`
- Purpose: core/hub IRQ handling, fence signaling, MMU fault reporting, and binner overflow-memory recovery.
- Key symbols: `v3d_irq`, `v3d_hub_irq`, `v3d_overflow_mem_work`, `v3d_irq_init/enable/disable/reset`.
- Dependencies/integration: couples active scheduler jobs to hardware completion IRQs, allocates extra BOs on bin OOM, and decodes MMU violator AXI IDs by hardware generation.
- Risks: overflow-memory worker races against job completion by design; `queue->active_job` assumptions are critical; shared single-line IRQ mode must delegate to hub handler correctly.
