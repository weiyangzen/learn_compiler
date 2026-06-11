# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_sriov_vf.h

Source group: `group-001843-4c0949228340`
Grouped report: `Docs/researches/groups/group-001843-4c0949228340_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_sriov_vf.h`
- Purpose: Public VF SR-IOV lifecycle/migration/debugfs interface.
- Important symbols/config: Declares early/late init, migration support query/disable, and debugfs registration.
- Dependencies/integration/risk/study: Mostly a dispatch header for VF-specific initialization code. Read with `xe_sriov_vf.c` and `xe_sriov_vf_ccs.h` to understand what “late init” actually enables.
