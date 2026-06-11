# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_connectors.h

Source group: `group-001321-4f3e2903f879`
Grouped report: `Docs/researches/groups/group-001321-4f3e2903f879_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_connectors.h`
Purpose: public declarations for connector helpers used elsewhere in AMDGPU display code.

Important symbols/configuration:
- Exports `amdgpu_connector_hotplug`, `amdgpu_connector_get_monitor_bpc`, `amdgpu_connector_encoder_get_dp_bridge_encoder_id`, `amdgpu_connector_is_dp12_capable`, and `amdgpu_connector_add`.

Dependencies:
- Relies on `struct drm_connector`, `struct amdgpu_device`, `struct amdgpu_i2c_bus_rec`, `struct amdgpu_hpd`, and `struct amdgpu_router` from surrounding headers.

Integration role:
- Small API surface for display bring-up and DP capability queries.

Risks:
- Header shows this module is intentionally narrow; most connector behavior stays private to the `.c` file.

Study notes:
- Use it as an index of externally consumed connector entry points.
