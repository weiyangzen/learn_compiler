# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_hw_fence.c

Source group: `group-001838-c521ed12b5f3`
Grouped report: `Docs/researches/groups/group-001838-c521ed12b5f3_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_hw_fence.c`
- Purpose: dma-fence implementation backed by hardware-written seqnos and signaled via per-engine-class IRQ work.
- Important symbols/configuration: module-level slab cache; `xe_hw_fence_irq_init()/run()/finish()` manage pending fence list and irq_work callback; `xe_hw_fence_ctx_init()` seeds dma-fence context and seqno; `xe_hw_fence_init()` binds fence to seqno map; `xe_hw_fence_signaled()` compares fence seqno against memory; `xe_hw_fence_enable_signaling()` queues the fence on the IRQ pending list.
- Dependencies/integration: uses Linux dma-fence, irq_work, iosys-map reads, per-class `xe_hw_fence_irq`, and GT/device naming for tracing/debug.
- Risks: signaling correctness depends on seqno memory visibility and monotonicity; pending list is protected by the fence lock embedded in dma-fence init; module exit uses `rcu_barrier()` because fence objects free via RCU.
