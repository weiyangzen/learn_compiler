# Research: sources/bpf-next/include/linux/iio/sysfs.h

Source group: `group-003765-66debb9ff045`
Grouped report: `Docs/researches/groups/group-003765-66debb9ff045_research.md`

## `sources/bpf-next/include/linux/iio/sysfs.h`
Purpose: sysfs attribute helpers for IIO devices and buffers.  
Important symbols: `struct iio_dev_attr`, `struct iio_const_attr`, conversion helpers, generic attribute-construction macros (`IIO_ATTR*`, `IIO_DEVICE_ATTR*`, `IIO_CONST_ATTR*`), and common standardized attributes like sampling frequency and integration time availability.  
Dependencies/integration: used by drivers and core code to build sysfs-visible attributes with optional channel/buffer context.  
Risks/study notes: many macros encode old sysfs permission constants like `S_IRUGO`; readers should treat this as legacy kernel sysfs plumbing, not modern standalone API design.
