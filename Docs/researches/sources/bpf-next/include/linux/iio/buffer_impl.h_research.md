# Research: sources/bpf-next/include/linux/iio/buffer_impl.h

Source group: `group-003764-39d37037f048`
Grouped report: `Docs/researches/groups/group-003764-39d37037f048_research.md`

## `sources/bpf-next/include/linux/iio/buffer_impl.h`
- Purpose: internal IIO buffer implementation details, only active when `CONFIG_IIO_BUFFER` is enabled.
- Important symbols: `INDIO_BUFFER_FLAG_FIXED_WATERMARK`, `struct iio_buffer_access_funcs`, `struct iio_buffer`, `iio_update_buffers()`, `iio_buffer_init()`, `iio_buffer_get()/put()`, `iio_buffer_signal_dmabuf_done()`.
- Dependencies/integration: ties sysfs/configuration, buffer lists, refcounting, DMABUF plumbing, and device attachment together. Higher-level buffer backends implement `iio_buffer_access_funcs`.
- Risks: many fields are core-private despite public visibility. Callers must respect the conditional compilation boundary; without `CONFIG_IIO_BUFFER`, only no-op `get/put` stubs remain.
- Study notes: this header defines the real contract buffer implementations must satisfy.
