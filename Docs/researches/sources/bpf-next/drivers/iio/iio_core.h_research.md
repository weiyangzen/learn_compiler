# Research: sources/bpf-next/drivers/iio/iio_core.h

Source group: `group-001946-3f8f6bf4d90a`
Grouped report: `Docs/researches/groups/group-001946-3f8f6bf4d90a_research.md`

## `sources/bpf-next/drivers/iio/iio_core.h`
Purpose: internal IIO core header for device/buffer/event/sysfs plumbing, not intended for individual drivers. Important symbols: `struct iio_dev_buffer_pair`, `struct iio_ioctl_handler`, sysfs helpers like `__iio_add_chan_devattr()` / `iio_device_register_sysfs_group()`, value formatter `iio_format_value()`, and buffer/event registration APIs. Dependencies: core IIO implementation plus conditional `CONFIG_IIO_BUFFER`. Integration role: provides the internal contracts that the IIO core uses to register sysfs, ioctl hooks, buffer file operations, and event interfaces. Risks/study notes: buffer helpers compile to stubs when `CONFIG_IIO_BUFFER` is disabled, which is important when reading driver code that assumes they exist via higher-level wrappers.
