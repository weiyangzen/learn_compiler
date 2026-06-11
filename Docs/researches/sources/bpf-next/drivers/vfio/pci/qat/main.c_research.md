# Research: sources/bpf-next/drivers/vfio/pci/qat/main.c

Source group: `group-003470-432149da14fc`
Grouped report: `Docs/researches/groups/group-003470-432149da14fc_research.md`

## `sources/bpf-next/drivers/vfio/pci/qat/main.c`
Purpose: implements VFIO migration support for Intel QAT VFs using an external `qat_mig_dev` abstraction, with separate pre-copy setup data and stop-copy full state handling. Important symbols: `qat_vf_migration_file`, save/resume file ops, `qat_vf_save_device_data`, `qat_vf_pci_step_device_state`, reset handling, and migration ops registration. Dependencies/integration: relies on `linux/qat/qat_mig_dev.h` APIs for open/save/load/suspend/resume/reset and uses `vfio_pci_core` for the base device lifecycle. Risks/study notes: the migration blob is a shared in-memory buffer owned by `qat_mig_dev`; pre-copy and stop-copy reuse the same file concept but different size/validation semantics; state arcs deliberately collapse P2P into full suspend behavior.
