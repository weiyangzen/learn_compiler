# Research: sources/bpf-next/drivers/iio/buffer/industrialio-buffer-cb.c

Source group: `group-001939-103f541f4324`
Grouped report: `Docs/researches/groups/group-001939-103f541f4324_research.md`

## `sources/bpf-next/drivers/iio/buffer/industrialio-buffer-cb.c`
Implements a callback-backed `iio_buffer` used by in-kernel consumers that want pushed samples delivered via a non-sleeping callback. The main API surface is `iio_channel_get_all_cb()`, `iio_channel_start_all_cb()`, `iio_channel_stop_all_cb()`, and `iio_channel_release_all_cb()`, backed by `struct iio_cb_buffer` and `.store_to = iio_buffer_cb_store_to`. Integration role is a software/triggered IIO buffer adapter for consumer drivers; risks are cross-device channel mixes being rejected, callback context constraints being strict, and ownership being tied to `iio_buffer_put()` release semantics.
