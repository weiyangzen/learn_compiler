# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_sriov.h

Source group: `group-001842-241fb08e5ee9`
Grouped report: `Docs/researches/groups/group-001842-241fb08e5ee9_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_sriov.h`
- Purpose: common SR-IOV API/macros.
- Important symbols: mode helpers, init hooks, and `IS_SRIOV_{PF,VF}` macros.
- Integration role: ubiquitous mode tests used throughout Xe.
- Study notes: `xe_device_sriov_mode()` asserts that mode was probed first.
