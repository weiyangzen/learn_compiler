# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_common_drv.h

Source group: `group-001240-41cdf75641ea`
Grouped report: `Docs/researches/groups/group-001240-41cdf75641ea_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_common_drv.h`
Umbrella internal driver API. It defines driver versioning, device status bits, event enums, service registration structure, major lifecycle/reset/AE/ISR/sysfs/SR-IOV prototypes, and inline helpers to obtain PMISC/ETR/ARAM BAR bases. Nearly all common and per-device code depends on it. Study note: this header is the subsystem’s internal contract surface; status-bit semantics and helper availability are spread across many modules.
