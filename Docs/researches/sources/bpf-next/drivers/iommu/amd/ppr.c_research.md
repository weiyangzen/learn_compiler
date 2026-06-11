# Research: sources/bpf-next/drivers/iommu/amd/ppr.c

Source group: `group-002046-9f57ef50df33`
Grouped report: `Docs/researches/groups/group-002046-9f57ef50df33_research.md`

## `sources/bpf-next/drivers/iommu/amd/ppr.c`
Purpose: AMD page-request log (PPR) allocation, enablement, polling, fault translation to IOPF events, and per-IOMMU IOPF queue management.

Important symbols/configuration:
- Log lifecycle: `amd_iommu_alloc_ppr_log()`, `amd_iommu_enable_ppr_log()`, `amd_iommu_free_ppr_log()`, `amd_iommu_restart_ppr_log()`.
- Entry validation/translation: `ppr_is_valid()`, `ppr_flag_to_fault_perm()`, `iommu_call_iopf_notifier()`.
- Polling path: `amd_iommu_poll_ppr_log()` handles log ring traversal, delayed entry visibility workaround, erratum clearing, and notifier dispatch.
- IOPF queue hooks: `amd_iommu_iopf_init()`, `amd_iommu_iopf_uninit()`, `amd_iommu_iopf_add_device()`, `amd_iommu_iopf_remove_device()`, `amd_iommu_page_response()`.

Dependencies:
- AMD hardware register definitions, Linux IOPF queue API, MMU notifier/fault structures, PCI device lookup, `amd_iommu_complete_ppr()` from `iommu.c`.

Integration role:
- Supplies PPR interrupt-side handling used by `iommu.c` thread handlers.
- Bridges PRI/PPR-capable devices into the generic I/O page fault reporting/response path.

Risks:
- The code assumes `dev_iommu_priv_get()` returns valid `max_pasids`; invalid device state yields dropped/failed requests.
- PPR entries are ignored or aborted for GN=0, reserved flags, unknown request types, or invalid PASIDs.
- Hardware timing/errata workarounds are explicit; removing them would be dangerous.

Study notes:
- Follow the sequence: PPR log entry -> validate -> `iopf_fault` -> `iommu_report_device_fault()` -> response returns via `amd_iommu_page_response()`.
