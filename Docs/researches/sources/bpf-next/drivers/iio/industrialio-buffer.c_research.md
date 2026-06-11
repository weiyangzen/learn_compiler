# Research: sources/bpf-next/drivers/iio/industrialio-buffer.c

Source group: `group-001951-b8ccde65f92a`
Grouped report: `Docs/researches/groups/group-001951-b8ccde65f92a_research.md`

## `sources/bpf-next/drivers/iio/industrialio-buffer.c`
- Purpose: IIO buffer core for read/write/poll paths, scan-mask sysfs, buffer activation/reconfiguration, demuxing, and newer DMA-BUF based queueing.
- Important symbols: `iio_buffer_read()/write()/poll()`, `iio_update_buffers()`, `iio_enable_buffers()/iio_disable_buffers()`, scan-mask helpers, demux machinery (`struct iio_demux_table`, `iio_buffer_update_demux()`), sysfs alloc/free (`iio_buffers_alloc_sysfs_and_mask()`), and DMA-BUF helpers around `struct iio_dmabuf_priv` and `struct iio_dma_fence`.
- Dependencies/configuration: depends on buffer access vtable methods (`read`, `write`, `store_to`, `enable`, `request_update`, DMA-BUF hooks, etc.), `iio_dev_opaque` locks, trigger attach/detach helpers, sysfs attribute generation from channel scan metadata, and kernel DMA-BUF / fence / reservation APIs.
- Integration role: central coordinator between device/channel metadata from `industrialio-core.c`, concrete buffer implementations via `buffer->access`, and userspace interfaces through char-dev fds and sysfs `buffer*`/`scan_elements`.
- Risks: multi-long `available_scan_masks` are only partially supported and explicitly called out as hazardous; `iio_verify_update()` enforces only one hardware buffer at a time; failures during enable/disable cause aggressive teardown via `iio_buffer_deactivate_all()` rather than recovery; DMA-BUF flows rely on correct reservation/fence discipline from both sides.
- Study notes: the critical path is config validation -> optional per-buffer `request_update` -> disable current set -> activate/deactivate list membership -> recompute scan bytes/demux -> enable buffers/trigger. The DMA-BUF enqueue path adds fences before delegating to the buffer backend and signals completion asynchronously via `iio_buffer_signal_dmabuf_done()`.
