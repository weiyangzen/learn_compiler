# Research: sources/bpf-next/drivers/vfio/vfio_main.c

Source group: `group-003472-2bf297310e13`
Grouped report: `Docs/researches/groups/group-003472-2bf297310e13_research.md`

## `sources/bpf-next/drivers/vfio/vfio_main.c`
Purpose: VFIO core device framework, file operations, feature ioctls, migration/logging plumbing, and module init/teardown. Important symbols are device-set management (`vfio_assign_device_set()`), device allocation/registration, open/close sequencing via `vfio_df_open()/vfio_df_close()`, migration FSM helper `vfio_mig_get_next_state()`, and generic helpers like `vfio_pin_pages()` / `vfio_dma_rw()`. Integration role: every VFIO bus driver and IOMMU backend connects here, and this file also bridges cdev, group, runtime PM, KVM association, and IOMMUFD. Risks/study notes: many user ABI branches are multiplexed through one ioctl path, so driver capability flags (`migration_flags`, `log_ops`, `device_feature`) must stay consistent; migration support especially depends on drivers implementing only the arcs that `vfio_mig_get_next_state()` expects.
