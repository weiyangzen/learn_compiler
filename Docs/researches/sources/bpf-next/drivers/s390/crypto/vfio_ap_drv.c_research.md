# Research: sources/bpf-next/drivers/s390/crypto/vfio_ap_drv.c

Source group: `group-003159-267af2e9bdd0`
Grouped report: `Docs/researches/groups/group-003159-267af2e9bdd0_research.md`

## `sources/bpf-next/drivers/s390/crypto/vfio_ap_drv.c`
- Purpose: Top-level VFIO AP driver/module bootstrap. It creates the synthetic “matrix” parent device and registers the AP bus driver and mdev infrastructure.
- Important symbols: Global `matrix_dev` and `vfio_ap_dbf_info`; `features_show()` advertises `guest_matrix hotplug ap_config`; `ap_queue_ids[]` limits support to CEX4-CEX8 queue types; `vfio_ap_drv` connects AP-bus callbacks from `vfio_ap_ops.c`; `vfio_ap_matrix_dev_create()` builds the root device, custom bus, matrix device, and driver; `vfio_ap_init()` sequences debug init, AP instruction availability check, matrix-device creation, AP driver register, and mediated-device register.
- Dependencies/configuration: Requires AP bus support, mediated device support, and facility 12 for optional `ap_qci()` config discovery. Uses `root_device_register()`, a private `matrix_bus`, and standard driver/device registration APIs.
- Integration role: Owns process lifetime for the VFIO AP subsystem. `matrix_dev` becomes the anchor object shared heavily by `vfio_ap_ops.c`.
- Risks: Error unwinding is multi-stage and subtle; e.g. `root_device_unregister()` is paired manually rather than by devm helpers. `features_show()` is effectively an ABI declaration for userspace. The AP support list is hard-coded to type-10-and-later adapters.
- Study notes: This file is mostly orchestration. The real policy and queue/KVM logic live in `vfio_ap_ops.c`, but that file assumes `matrix_dev` is initialized exactly as done here.
