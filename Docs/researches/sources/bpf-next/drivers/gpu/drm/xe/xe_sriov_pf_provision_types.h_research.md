# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_sriov_pf_provision_types.h

Source group: `group-001843-4c0949228340`
Grouped report: `Docs/researches/groups/group-001843-4c0949228340_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_sriov_pf_provision_types.h`
- Purpose: Defines PF provisioning mode state stored in device PF data.
- Important symbols/config: `enum xe_sriov_provisioning_mode` with `AUTO` and `CUSTOM`; `AUTO` is asserted to be zero. `struct xe_sriov_pf_provision` currently only stores `mode`.
- Dependencies/integration/risk/study: Used by PF runtime state and provisioning APIs. The semantics matter: AUTO ties lifecycle to VF enable/disable, CUSTOM makes VF resources sticky until explicitly changed.
