# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sriov_pf_service.c

Source group: `group-001835-6f3fc121af5a`
Grouped report: `Docs/researches/groups/group-001835-6f3fc121af5a_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sriov_pf_service.c`
- Purpose: PF-side VF service endpoint. It exposes VF/PF ABI handshake and runtime register query over GuC relay, and maintains a cached runtime register snapshot shared with VFs.
- Important symbols: platform/version-specific runtime register tables; `xe_gt_sriov_pf_service_init()/update()` allocate and refresh cached runtime state; `xe_gt_sriov_pf_service_process_request()` dispatches `VF2PF_HANDSHAKE` and `VF2PF_QUERY_RUNTIME`.
- Dependencies/integration: depends on GuC relay ABI, MMIO reads, device/platform version macros, negotiated service version checks in device-level PF service code, and debugfs printing.
- Risks: supported runtime register list is hardcoded per graphics version/platform; malformed request/response lengths are strictly rejected; query pagination assumes response payload sizing in units of packed `reg_data`; unsupported platforms return `-ENOPKG`.
- Study notes: this file is the PF mirror of VF runtime/config discovery. The cached runtime register mechanism exists because some registers are inaccessible to VFs directly.
