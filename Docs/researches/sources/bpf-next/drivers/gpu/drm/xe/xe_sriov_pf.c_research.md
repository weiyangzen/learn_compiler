# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_sriov_pf.c

Source group: `group-001842-241fb08e5ee9`
Grouped report: `Docs/researches/groups/group-001842-241fb08e5ee9_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_sriov_pf.c`
- Purpose: PF-specific readiness checks and lifecycle initialization.
- Important symbols: `xe_sriov_pf_readiness()`, `xe_sriov_pf_init_early()`, `xe_sriov_pf_init_late()`, `xe_sriov_pf_wait_ready()`, lockdown guard helpers, and `xe_sriov_pf_print_vfs_summary()`.
- Dependencies/integration: consults configfs policy, PCI VF counts, GuC enablement, per-GT PF init, PF migration/service setup, and debug/admin guard infrastructure.
- Risks: PF mode can be downgraded to native mode if prerequisites fail. Guard/lockdown state is important for VF enable sequencing.
- Study notes: this file is the policy gatekeeper for whether PF features come up at all.
