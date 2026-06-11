# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_sriov_types.h

Source group: `group-001843-4c0949228340`
Grouped report: `Docs/researches/groups/group-001843-4c0949228340_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_sriov_types.h`
- Purpose: Common SR-IOV identifier and mode definitions.
- Important symbols/config: `VFID(n)`/`PFID`, and `enum xe_sriov_mode` with `NONE`, `PF`, `VF`; `NONE` intentionally starts at 1 to catch too-early probes/checks.
- Dependencies/integration/risk/study: These macros and enums underpin nearly all SR-IOV code in this subset. The 1-based VF numbering matches PCI SR-IOV conventions and shows up in sysfs/debugfs naming and PF metadata indexing.
