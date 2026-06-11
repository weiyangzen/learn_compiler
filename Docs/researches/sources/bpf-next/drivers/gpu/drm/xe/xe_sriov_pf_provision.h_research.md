# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_sriov_pf_provision.h

Source group: `group-001843-4c0949228340`
Grouped report: `Docs/researches/groups/group-001843-4c0949228340_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_sriov_pf_provision.h`
- Purpose: Public PF provisioning interface for other Xe SR-IOV code.
- Important symbols/config: Declares bulk/VF apply/query APIs for EQ/PT/priority/VRAM, VF auto-provisioning entrypoints, and `xe_sriov_pf_provision_set_mode()`. Inline helper `xe_sriov_pf_provision_set_custom_mode()` hardwires mode switching to `CUSTOM`.
- Dependencies/integration/risk/study: Depends on `xe_sriov_pf_provision_types.h` for the mode enum and `struct xe_device` forward declaration. Study this header together with sysfs/debugfs writers to see which uABI/control surfaces map to which provisioning primitive.
