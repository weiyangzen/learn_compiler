# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sriov_pf_migration.h

Source group: `group-001835-6f3fc121af5a`
Grouped report: `Docs/researches/groups/group-001835-6f3fc121af5a_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sriov_pf_migration.h`
- Purpose: public PF migration API and one constant for GuC migration size assumptions.
- Important symbols: `XE_GT_SRIOV_PF_MIGRATION_GUC_DATA_MAX_SIZE` and the save/restore/ring APIs.
- Dependencies/integration: included by PF control and higher PF migration plumbing.
- Risks/study notes: the comment says the GuC size cap is a temporary hardcoded assumption and should eventually come from a query.
