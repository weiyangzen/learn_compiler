# Research: sources/bpf-next/drivers/iio/industrialio-sw-device.c

Source group: `group-001951-b8ccde65f92a`
Grouped report: `Docs/researches/groups/group-001951-b8ccde65f92a_research.md`

## `sources/bpf-next/drivers/iio/industrialio-sw-device.c`
- Purpose: configfs-backed registry and factory for software IIO device types and instances.
- Important symbols: global type list with `iio_register_sw_device_type()` / `iio_unregister_sw_device_type()`, instance constructors `iio_sw_device_create()` / `iio_sw_device_destroy()`, and configfs group ops `device_make_group()` / `device_drop_group()`.
- Dependencies/configuration: depends on the exported configfs subsystem from `industrialio-configfs.c`, module refcounting on device-type owners, and per-type probe/remove ops.
- Integration role: exposes `/config/iio/devices/<type>/<instance>` style creation flow where registering a type creates a default configfs subgroup and creating a configfs item probes a software device instance.
- Risks: duplicate type names are rejected; failed `configfs_register_default_group()` leaves the list entry intact here, unlike the trigger variant, so callers need to notice the returned error and clean up appropriately; object lifetime depends on both configfs reference counting and manual module refs.
- Study notes: the type name comes from the parent configfs group’s `ci_name`, so configfs hierarchy directly selects the software-device backend.
