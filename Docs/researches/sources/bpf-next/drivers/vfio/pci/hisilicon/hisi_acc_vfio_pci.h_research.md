# Research: sources/bpf-next/drivers/vfio/pci/hisilicon/hisi_acc_vfio_pci.h

Source group: `group-003469-799967d488da`
Grouped report: `Docs/researches/groups/group-003469-799967d488da_research.md`

## `sources/bpf-next/drivers/vfio/pci/hisilicon/hisi_acc_vfio_pci.h`
- Purpose: private definitions for the HiSilicon ACC VFIO PCI migration driver.
- Important symbols/config: QM register offsets and polling constants; migration modes in `enum hw_drv_mode`; migration payload `struct acc_vf_data`; per-file state `struct hisi_acc_vf_migration_file`; per-device state `struct hisi_acc_vf_core_device`.
- Dependencies/integration: shared only by `hisi_acc_vfio_pci.c`, but its structs define the migration stream format and per-device runtime state.
- Risks: `struct acc_vf_data` is effectively a migration ABI blob; fields like `QM_MATCH_SIZE`, magic/version values, and DMA address packing must stay compatible with userspace migration data.
- Study notes: read this before the `.c` file; it clarifies which fields are “match” metadata versus full device-save state.
