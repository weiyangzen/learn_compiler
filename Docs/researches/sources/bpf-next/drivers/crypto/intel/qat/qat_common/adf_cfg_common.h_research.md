# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_cfg_common.h

Source group: `group-001240-41cdf75641ea`
Grouped report: `Docs/researches/groups/group-001240-41cdf75641ea_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_cfg_common.h`
Shared config constants and public-ish ABI types. Defines string sizes, device count limits, service-type enums, config value types, device-type enum, ioctl numbers, and `struct adf_dev_status_info`. This header bridges kernel control-plane code and userspace-facing ioctl layouts. Risk note: changes here are ABI-sensitive because `adf_ctl_drv.c` copies these structs across the ioctl boundary.
