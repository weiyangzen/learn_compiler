# Research: sources/bpf-next/tools/iio/iio_utils.h

Source group: `group-004418-55b691e52b68`
Grouped report: `Docs/researches/groups/group-004418-55b691e52b68_research.md`

## `sources/bpf-next/tools/iio/iio_utils.h`
- Public header for the IIO helper library. It defines `struct iio_channel_info`, path-format macros, `IIO_MAX_NAME_LENGTH`, and prototypes for channel discovery and sysfs access helpers.
- Important symbols: `FORMAT_SCAN_ELEMENTS_DIR`, `FORMAT_EVENTS_DIR`, `FORMAT_TYPE_FILE`, `iioutils_check_suffix()`, and the `iio_channel_info` fields used by `iio_generic_buffer.c`.
- Study note: this header captures the metadata contract between sysfs parsing and sample decoding.
