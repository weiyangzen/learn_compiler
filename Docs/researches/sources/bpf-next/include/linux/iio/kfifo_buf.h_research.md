# Research: sources/bpf-next/include/linux/iio/kfifo_buf.h

Source group: `group-003765-66debb9ff045`
Grouped report: `Docs/researches/groups/group-003765-66debb9ff045_research.md`

## `sources/bpf-next/include/linux/iio/kfifo_buf.h`
Purpose: API for attaching a software kfifo-backed IIO buffer to a device.  
Important symbols: `iio_kfifo_allocate/free()` and `devm_iio_kfifo_buffer_setup_ext()` with a convenience macro.  
Dependencies/integration: consumed by IIO drivers that want non-triggered or simple buffered capture through the common kfifo implementation.  
Risks/study notes: this is thin glue; buffer attributes and setup ops are customizable, so behavior depends heavily on caller-supplied callbacks rather than anything in the header.
