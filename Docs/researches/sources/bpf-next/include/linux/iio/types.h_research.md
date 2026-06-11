# Research: sources/bpf-next/include/linux/iio/types.h

Source group: `group-003765-66debb9ff045`
Grouped report: `Docs/researches/groups/group-003765-66debb9ff045_research.md`

## `sources/bpf-next/include/linux/iio/types.h`
Purpose: kernel-side IIO type enums and value-format conventions layered on top of UAPI types.  
Important symbols: `enum iio_event_info`, `IIO_VAL_*` return-format constants, `enum iio_available_type`, `enum iio_chan_info_enum`.  
Dependencies/integration: ubiquitous across IIO driver callbacks and sysfs/event code.  
Risks/study notes: these enums are effectively shared protocol between drivers and core; `read_raw`/`read_avail` implementations must return the matching `IIO_VAL_*`/`IIO_AVAIL_*` codes precisely.
