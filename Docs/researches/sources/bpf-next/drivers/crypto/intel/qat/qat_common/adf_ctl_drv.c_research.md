# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_ctl_drv.c

Source group: `group-001240-41cdf75641ea`
Grouped report: `Docs/researches/groups/group-001240-41cdf75641ea_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_ctl_drv.c`
Userspace control character device for QAT management. It registers `/dev/qat_adf_ctl`, handles ioctls for config injection, device start/stop, device count, and status queries, and also owns subsystem-wide init/exit for misc workqueues, AER, PF/VF workqueues, and crypto/compression service registration. Dependencies include the config DB, device manager, device lifecycle helpers, and user ABI structs. Integration role: this is the administrative control plane for devices after PCI enumeration. Risks/study notes: config ingestion walks user-provided linked lists with fixed section/key limits; stop-all shuts down VFs before PFs; ioctl ABI is brittle by nature.
