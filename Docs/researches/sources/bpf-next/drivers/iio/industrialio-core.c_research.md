# Research: sources/bpf-next/drivers/iio/industrialio-core.c

Source group: `group-001951-b8ccde65f92a`
Grouped report: `Docs/researches/groups/group-001951-b8ccde65f92a_research.md`

## `sources/bpf-next/drivers/iio/industrialio-core.c`
- Purpose: main IIO core for device allocation/registration, sysfs/debugfs exposure, clock/timestamp handling, channel attribute creation, char-device setup, and high-level unregister/cleanup ordering.
- Important symbols: `iio_bus_type`, `iio_device_alloc()/free()`, `__iio_device_register()`, `iio_device_unregister()`, `iio_device_register_sysfs_group()`, `iio_format_value()`, `iio_str_to_fixpoint()`, channel attribute builders `__iio_add_chan_devattr()` / `iio_device_add_channel_sysfs()`, and clock helpers `iio_device_set_clock()` / `iio_get_time_ns()`.
- Dependencies/configuration: builds on `iio_dev_opaque`, buffer/event/trigger submodules, `CONFIG_DEBUG_FS`, character-device allocation via `alloc_chrdev_region`, firmware-node label lookup, and device-provided callbacks in `indio_dev->info`.
- Integration role: orchestrator that ties together per-channel metadata, sysfs groups, debugfs, event sets, attached buffers, trigger-consumer support, and the final device node/cdev lifecycle.
- Risks: registration assumes driver metadata is coherent; explicit checks reject duplicate `scan_index` values and mixing `read_label` with per-channel `extend_name`; available scan masks with multi-long width are only “sanity warned”, not fully fixed; unregister sets `indio_dev->info = NULL` under lock so open file handles must tolerate teardown.
- Study notes: `__iio_device_register()` ordering matters: debugfs -> buffer sysfs/masks -> device sysfs -> eventset -> trigger consumer -> cdev setup. Attribute naming logic in `__iio_device_attr_init()` is central to the ABI shape of channel sysfs filenames.
