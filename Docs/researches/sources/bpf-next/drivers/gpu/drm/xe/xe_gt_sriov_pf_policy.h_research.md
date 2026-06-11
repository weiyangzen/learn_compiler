# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sriov_pf_policy.h

Source group: `group-001835-6f3fc121af5a`
Grouped report: `Docs/researches/groups/group-001835-6f3fc121af5a_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sriov_pf_policy.h`
- Purpose: declares PF policy management APIs and scheduler-group capability queries.
- Important symbols: setters/getters, support predicates, init/sanitize/reprovision/print.
- Dependencies/integration: used by PF debugfs and PF reset/reprovision flows.
- Risks/study notes: the header reflects clear separation between capability queries and state mutation.
