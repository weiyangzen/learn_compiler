# Research: sources/bpf-next/drivers/vfio/pci/hisilicon/hisi_acc_vfio_pci.c

Source group: `group-003469-799967d488da`
Grouped report: `Docs/researches/groups/group-003469-799967d488da_research.md`

## `sources/bpf-next/drivers/vfio/pci/hisilicon/hisi_acc_vfio_pci.c`
- Purpose: specialized VFIO PCI driver for HiSilicon accelerator VFs, adding live migration save/restore, migration debugfs, BAR2 access filtering, and PF/VF QM state coordination on top of `vfio_pci_core`.
- Important symbols/config: large migration state machine around `hisi_acc_vfio_pci_set_device_state()` and `struct hisi_acc_vf_migration_file`; hardware save/restore helpers `vf_qm_state_save()`, `vf_qm_load_data()`, `hisi_acc_check_int_state()`; dual modes `HW_ACC_MIG_VF_CTRL` vs `HW_ACC_MIG_PF_CTRL`; custom read/write/mmap/get-region paths restrict guest BAR2 view.
- Dependencies/integration: depends on HiSilicon QM/PF drivers (`hisi_*_get_pf_driver`, mailbox commands, QM registers), `vfio_pci_core`, VFIO migration ops, debugfs, anon inodes, and PCI AER callbacks. Probe selects migration-capable ops only when PF QM exists and hardware version is new enough.
- Risks: this is stateful and hardware-coupled code with many failure edges: migration data version matching, PF/VF synchronization, reset races, BAR exposure differences by hardware mode, and file-backed migration streams that must be disabled/fput safely. Several paths reuse shared `vf_qm` state under multiple mutexes.
- Study notes: separate the code into four themes: low-level QM register helpers, migration file read/write ABI, VFIO migration state transitions, and VFIO PCI wrapper hooks. The migration flow is unusually rich compared with typical VFIO PCI drivers.
