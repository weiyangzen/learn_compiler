# Research: sources/bpf-next/drivers/iio/buffer/industrialio-hw-consumer.c

Source group: `group-001939-103f541f4324`
Grouped report: `Docs/researches/groups/group-001939-103f541f4324_research.md`

## `sources/bpf-next/drivers/iio/buffer/industrialio-hw-consumer.c`
Provides an IIO hardware-consumer abstraction for devices directly wired to IIO providers in hardware, without software data movement. Important symbols are `struct iio_hw_consumer`, per-provider `hw_consumer_buffer`, and enable/disable entry points that call `iio_update_buffers()` on each provider device. Integration role is enabling hardware-routed buffer connections across multiple channels/devices; risk is mostly lifecycle-related, especially the per-device buffer list and scan mask construction from `iio_channel_get_all()`.
