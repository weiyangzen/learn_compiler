# Research: sources/bpf-next/drivers/soc/microchip/mpfs-sys-controller.c

Source group: `group-003290-6d674111fde8`
Grouped report: `Docs/researches/groups/group-003290-6d674111fde8_research.md`

## `sources/bpf-next/drivers/soc/microchip/mpfs-sys-controller.c`
- Purpose: mailbox-backed system controller service for PolarFire SoC, plus subdevice instantiation for services like RNG/generic-service/auto-update.
- Important symbols: `struct mpfs_sys_controller`, exported APIs `mpfs_blocking_transaction()`, `mpfs_sys_controller_get_flash()`, `mpfs_sys_controller_get()`, and per-compatible subdevice tables.
- Dependencies/integration: depends on mailbox, optional MTD lookup via `microchip,bitstream-flash`, and DT-compatible match data that chooses which static subdevices to register.
- Risks: `transaction_lock` is global, so all controller users serialize across all instances. Failure detection is asymmetric: success is IRQ/completion-driven, while failure becomes timeout plus `resp_status` inspection. Subdevices are registered with `platform_device_register()` from static arrays, but remove only drops the controller ref; explicit subdevice unregister is not present in this file.
- Study notes: the consumer model is refcounted with `kref`; child drivers are expected to call `mpfs_sys_controller_get()` against their parent.
