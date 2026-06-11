# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_sriov_pf.h

Source group: `group-001842-241fb08e5ee9`
Grouped report: `Docs/researches/groups/group-001842-241fb08e5ee9_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_sriov_pf.h`
- Purpose: PF API with `CONFIG_PCI_IOV` stubs.
- Integration role: lets the rest of the driver compile cleanly without SR-IOV support.
- Study notes: late init/wait-ready are only declared in the enabled branch where used.
