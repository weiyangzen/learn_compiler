# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_sriov_pf_service_types.h

Source group: `group-001843-4c0949228340`
Grouped report: `Docs/researches/groups/group-001843-4c0949228340_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_sriov_pf_service_types.h`
- Purpose: Defines PF-side service version structs.
- Important symbols/config: `struct xe_sriov_pf_service_version { u16 major, minor; }` and `struct xe_sriov_pf_service` with nested `version.base` and `version.latest`.
- Dependencies/integration/risk/study: Embedded in `struct xe_device_pf`; per-VF negotiated versions are stored elsewhere (`xe_sriov_metadata`). Minimal data-only file, but it defines the ABI bookkeeping layout consumed by service init/print/handshake code.
