# Research: sources/bpf-next/tools/iio/iio_utils.c

Source group: `group-004418-55b691e52b68`
Grouped report: `Docs/researches/groups/group-004418-55b691e52b68_research.md`

## `sources/bpf-next/tools/iio/iio_utils.c`
- Shared support library for the IIO tools. It discovers devices/triggers in sysfs, parses channel metadata from scan element files, reads scale/offset/type attributes, and provides typed sysfs read/write helpers.
- Important symbols: `iio_dir`, `iioutils_break_up_name()`, `iioutils_get_type()`, `build_channel_array()`, `find_type_by_name()`, and the `_write_sysfs_*`/`read_sysfs_*` helpers. Dependencies are the sysfs naming conventions under `/sys/bus/iio/devices`.
- Risks/study notes: this file encodes a lot of IIO sysfs conventions, so it is the study entry point for understanding the higher-level IIO tools. Matching both specific and generic channel names is a recurring pattern.
