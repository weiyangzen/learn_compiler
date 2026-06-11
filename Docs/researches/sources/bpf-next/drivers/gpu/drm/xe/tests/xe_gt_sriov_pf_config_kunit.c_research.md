# Research: sources/bpf-next/drivers/gpu/drm/xe/tests/xe_gt_sriov_pf_config_kunit.c

Source group: `group-001831-ef78c693cc9f`
Grouped report: `Docs/researches/groups/group-001831-ef78c693cc9f_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/tests/xe_gt_sriov_pf_config_kunit.c`
- Purpose: fake-device PF SR-IOV profile tests for fair sharing of contexts, doorbells, GGTT, and local memory across VFs.
- Important symbols: `pf_profile_fair_ctxs/dbs/ggtt/lmem`, `pf_set_admin_mode()`, `pf_set_usable_vram()`, parameter generators for VF count and VRAM size.
- Dependencies: fake PF device init, SR-IOV init, `lmtt_ml_ops`, GuC constants (`GUC_ID_MAX`, `GUC_NUM_DOORBELLS`), size/alignment helpers.
- Integration role: encodes policy expectations for PF resource partitioning under admin-only vs normal mode.
- Risks: strongly tied to sizing heuristics and thresholds; any policy change requires test updates. Several tests assert exact step-function outputs, not just invariants.
- Study notes: this is policy validation, not hardware IO. The most useful pieces are the bucketed expected sizes per VF-count range.
