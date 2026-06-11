# Research: sources/bpf-next/include/linux/iio/buffer.h

Source group: `group-003764-39d37037f048`
Grouped report: `Docs/researches/groups/group-003764-39d37037f048_research.md`

## `sources/bpf-next/include/linux/iio/buffer.h`
- Purpose: public generic IIO buffer interface for producers/consumers inside the kernel.
- Important symbols: `enum iio_buffer_direction`, `iio_push_to_buffers()`, `iio_pop_from_buffer()`, timestamped push helpers, scan-mask validation, and `iio_device_attach_buffer()`.
- Dependencies/integration: depends on core IIO device definitions. This is the high-level API buffer implementations and drivers call.
- Risks: `iio_push_to_buffers_with_ts()` checks `data_total_len` against `indio_dev->scan_bytes`; undersized producer buffers are rejected, which protects against silent overwrites.
- Study notes: note the deprecation of `iio_push_to_buffers_with_timestamp()` in favor of the length-aware helper.
