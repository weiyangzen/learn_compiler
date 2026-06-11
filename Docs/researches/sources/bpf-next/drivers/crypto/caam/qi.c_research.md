# Research: sources/bpf-next/drivers/crypto/caam/qi.c

Source group: `group-001227-ffda4e015406`
Grouped report: `Docs/researches/groups/group-001227-ffda4e015406_research.md`

## `sources/bpf-next/drivers/crypto/caam/qi.c`
- Purpose: CAAM Queue Interface backend for DPAA/QMan-based submission and completion. It manages per-CPU response FQs, per-context request FQs, congestion control, NAPI-driven dequeue, and a small slab cache for hot-path buffers.
- Important symbols: `caam_qi_enqueue()` builds a compound FD from `fd_sgt`, DMA-maps it, and enqueues to QMan with retry-on-`EBUSY`. `create_caam_req_fq()` and `alloc_rsp_fq_cpu()` bind FQs to CAAM/QMan channels. `caam_drv_ctx_init/update/rel()` manage shared-descriptor-backed QI contexts. `cgr_cb()` updates global congestion state. `caam_rsp_fq_dqrr_cb()` is the main completion path.
- Dependencies: QMan portal/FQ/CGR APIs, NAPI/netdev scaffolding, DMA/IOMMU translation, CAAM debugfs congestion hook, descriptor sizing helpers, and `caam_drv_private->domain` for IOVA-to-virt recovery.
- Integration role: alternative transport backend to `jr.c` for QI-capable platforms. Higher-level CAAM algorithm code can attach to `struct caam_drv_ctx` and submit frame-descriptor-based work instead of direct JR descriptors.
- Risks: completion recovers original request pointers by translating FD IOVA back to virtual addresses; that assumes valid IOMMU/domain mappings and durable request memory. `caam_qi_enqueue()` increments the context refcount before enqueue and decrements only on failure/completion, so lifecycle bugs would leak busy contexts. `caam_drv_ctx_update()` swaps request FQs live and relies on draining the old FQ correctly before killing it.
- Study notes: this file mixes CAAM semantics with QMan queueing mechanics. The main concepts to track are per-context request FQs, per-CPU response FQs, and the congestion group.
