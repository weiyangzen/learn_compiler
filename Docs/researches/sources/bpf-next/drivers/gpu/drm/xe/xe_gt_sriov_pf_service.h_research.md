# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sriov_pf_service.h

Source group: `group-001835-6f3fc121af5a`
Grouped report: `Docs/researches/groups/group-001835-6f3fc121af5a_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sriov_pf_service.h`
- Purpose: service API for PF init/update, runtime printing, and VF request processing.
- Important symbols: `xe_gt_sriov_pf_service_process_request()` is stubbed under `!CONFIG_PCI_IOV`.
- Dependencies/integration: included by PF service callers and debugfs.
- Risks/study notes: straightforward contract header.
