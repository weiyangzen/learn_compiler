# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_sriov_vf_ccs.c

Source group: `group-001843-4c0949228340`
Grouped report: `Docs/researches/groups/group-001843-4c0949228340_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_sriov_vf_ccs.c`
- Purpose: VF-side save/restore support for compression metadata (CCS) during migration, implemented via dedicated save/restore exec queues and batch-buffer pools.
- Important symbols/config: `xe_sriov_vf_ccs_init()`, `xe_sriov_vf_ccs_register_context()`, `xe_sriov_vf_ccs_rebase()`, `xe_sriov_vf_ccs_attach_bo()/detach_bo()`, `get_ccs_bb_pool_size()`, `alloc_bb_pool()`, and the ring programming workaround in `ccs_rw_update_ring()`. CCS migration is only enabled when migration is supported, the platform needs CCS BBs, and GuC ABI is new enough (`>= 1.23.0` for CCS BB support).
- Dependencies/integration/risk/study: Depends on exec queues/LRCs, memory pools, GuC context registration, BO migration helpers, and VF migration flags. Risks: repeated comments call out a GuC quirk requiring LRC head zero; `attach_bo()` overwrites `err` across both contexts without early exit; the BB pool size scales from system RAM, so resource footprint can be large and should be correlated with migration workload expectations.
