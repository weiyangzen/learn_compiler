# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_cfg_user.h

Source group: `group-001240-41cdf75641ea`
Grouped report: `Docs/researches/groups/group-001240-41cdf75641ea_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_cfg_user.h`
Userspace ioctl payload layouts for configuration control. Defines packed linked-list style section/key/value structs and `struct adf_user_cfg_ctl_data`. Consumed by `adf_ctl_drv.c`. Risk note: pointer-shaped fields are carried as unions with padding for compat, so layout stability matters across 32/64-bit userspace.
