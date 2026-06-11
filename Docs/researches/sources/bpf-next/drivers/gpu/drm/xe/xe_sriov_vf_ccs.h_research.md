# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_sriov_vf_ccs.h

Source group: `group-001843-4c0949228340`
Grouped report: `Docs/researches/groups/group-001843-4c0949228340_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_sriov_vf_ccs.h`
- Purpose: Public VF CCS migration interface and readiness helpers.
- Important symbols/config: Declares init, BO attach/detach, context re-registration, GGTT rebase hook, printer, and BB-address updater; provides `xe_sriov_vf_ccs_ready()` and `IS_VF_CCS_READY(xe)`.
- Dependencies/integration/risk/study: Used by VF migration and PM-resume paths. The readiness macro enforces VF mode and is the main guard around optional CCS functionality.
