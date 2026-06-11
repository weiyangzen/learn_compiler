# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_guc_tlb_inval.c

Source group: `group-001838-c521ed12b5f3`
Grouped report: `Docs/researches/groups/group-001838-c521ed12b5f3_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_guc_tlb_inval.c`
- Purpose: GuC-backed TLB invalidation backend, including global/GGTT/PPGTT invalidations and optional page reclamation signaling.
- Important symbols/configuration: `send_tlb_inval_*()` families; `normalize_invalidation_range()` computes power-of-two aligned range encoding; `guc_tlb_inval_asid_ops` vs `guc_tlb_inval_ctx_ops` selected by `xe->info.has_ctx_tlb_inval`; `xe_guc_tlb_inval_done_handler()` completes seqno tracking.
- Dependencies/integration: depends on `xe_tlb_inval` core, GuC CT transport, GT stats, VM lookup by ASID, exec-queue activity checks, MMIO fallback registers, and optional PRL suballoc objects.
- Risks: code explicitly assumes GuC processes invalidations in order; ctx-based PPGTT invalidation temporarily moves active exec queues onto a private list under VM read lock plus seqno lock; fallback behavior differs for VF, wedged, force-execlist, and no-range-invalidation platforms.
