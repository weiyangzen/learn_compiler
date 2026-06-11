# Research: sources/bpf-next/include/linux/iio/machine.h

Source group: `group-003765-66debb9ff045`
Grouped report: `Docs/researches/groups/group-003765-66debb9ff045_research.md`

## `sources/bpf-next/include/linux/iio/machine.h`
Purpose: defines static board-file mappings between IIO provider channels and in-kernel consumers.  
Important symbols: `struct iio_map` and `IIO_MAP()` macro.  
Dependencies/integration: provider channel labels match `iio_chan_spec.datasheet_name`; consumer matching uses device and channel strings.  
Risks/study notes: mapping is string-based, so naming drift between provider datasheet names and board data breaks consumers without compile-time protection.
