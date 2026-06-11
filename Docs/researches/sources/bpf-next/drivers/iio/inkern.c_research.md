# Research: sources/bpf-next/drivers/iio/inkern.c

Source group: `group-001952-38da0ee56b81`
Grouped report: `Docs/researches/groups/group-001952-38da0ee56b81_research.md`

## `sources/bpf-next/drivers/iio/inkern.c`
- Purpose: core consumer-side IIO channel lookup and access layer. It maintains a global `iio_map_list` for legacy machine mappings, resolves firmware `io-channels`/`io-channel-names`, and exports the common `iio_channel_get*()`, `iio_read_channel_*()`, `iio_write_channel_*()`, and `iio_convert_raw_to_processed()` APIs.
- Important symbols/config: `struct iio_map_internal`, `iio_map_array_register()/unregister()`, `fwnode_iio_channel_get_by_name()`, `iio_channel_get_all()`, `iio_multiply_value()`, and the `info_exist_lock`-guarded read/write helpers. Firmware lookup falls back to system map lookup only on specific errors (`-ENODEV`, some `-EINVAL`/`-ENOENT` cases).
- Dependencies/integration/risk notes: depends on IIO core internals, fwnode/device core, and producer drivers exposing `iio_info`. Lifetime is reference-counted with `iio_device_get()/put()` and many helpers have `devm_` wrappers. Risks are mostly semantic: global linear map lookup, subtle error-code control flow, intentional truncation of fractional offsets during raw-to-processed conversion, limited `read_avail` max/min support for non-`IIO_VAL_INT`, and page-aligned buffer requirements for `ext_info`/label reads.
