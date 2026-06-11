# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_sriov_vf_types.h

Source group: `group-001843-4c0949228340`
Grouped report: `Docs/researches/groups/group-001843-4c0949228340_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_sriov_vf_types.h`
- Purpose: Central VF-side SR-IOV runtime state.
- Important symbols/config: `struct xe_sriov_vf_relay_version` for negotiated PF ABI version; `struct xe_device_vf` stores `pf_version`, migration disabled flag, and CCS state.
- Dependencies/integration/risk/study: Consumed by VF handshake/migration/CCS code. Note the VF stores only a small subset of PF-visible state; most policy/provisioning remains PF-owned.
