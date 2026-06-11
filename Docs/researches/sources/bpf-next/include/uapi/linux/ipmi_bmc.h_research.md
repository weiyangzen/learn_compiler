# Research: sources/bpf-next/include/uapi/linux/ipmi_bmc.h

Source group: `group-003873-c35de0fbba2e`
Grouped report: `Docs/researches/groups/group-003873-c35de0fbba2e_research.md`

## `sources/bpf-next/include/uapi/linux/ipmi_bmc.h`
Purpose: tiny ioctl ABI for BMC-side IPMI controls. Important symbols: magic `__IPMI_BMC_IOCTL_MAGIC` and ioctls `IPMI_BMC_IOCTL_SET_SMS_ATN`, `CLEAR_SMS_ATN`, `FORCE_ABORT`. Dependencies/integration: only `<linux/ioctl.h>`; likely used by low-level BMC transport drivers/userspace helpers. Risks/study notes: no payload structs means semantics live entirely in ioctl meaning; implementation must enforce privilege and device-state constraints elsewhere.
