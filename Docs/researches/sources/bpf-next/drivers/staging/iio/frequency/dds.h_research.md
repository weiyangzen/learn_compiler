# Research: sources/bpf-next/drivers/staging/iio/frequency/dds.h

Source group: `group-003318-d5c8a114359b`
Grouped report: `Docs/researches/groups/group-003318-d5c8a114359b_research.md`

## `sources/bpf-next/drivers/staging/iio/frequency/dds.h`
- Purpose: macro header for generating repetitive IIO sysfs attribute names for DDS devices.
- Key symbols: `IIO_DEV_ATTR_FREQ`, `IIO_CONST_ATTR_FREQ_SCALE`, `IIO_DEV_ATTR_PHASE`, `IIO_DEV_ATTR_OUT_ENABLE`, `IIO_DEV_ATTR_OUT_WAVETYPE`, and related helpers.
- Dependencies/integration: included by `ad9832.c` and `ad9834.c` to standardize attribute naming under `/sys/bus/iio/devices/...`.
- Risks/study notes: header is naming glue only; no runtime logic.
