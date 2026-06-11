# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_mmhub.h

Source group: `group-001326-8a67abdea769`
Grouped report: `Docs/researches/groups/group-001326-8a67abdea769_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_mmhub.h`
Declares MMHUB RAS IDs, function table, client-ID naming helpers, and the top-level `amdgpu_mmhub` state. The function table covers frame-buffer location, GART control, VM PT setup, clock/power gating, fault enablement, and XGMI info.

This header is the ASIC-backend contract for MMHUB operations. Important helpers are `amdgpu_mmhub_init_client_info()` and `amdgpu_mmhub_client_name()`, which let fault/reporting code translate MMHUB client IDs into read/write names. Study note: `client_ids` is optional metadata; `amdgpu_mmhub_client_name()` returns `NULL` when out of range.
