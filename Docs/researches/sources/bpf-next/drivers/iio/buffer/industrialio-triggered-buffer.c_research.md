# Research: sources/bpf-next/drivers/iio/buffer/industrialio-triggered-buffer.c

Source group: `group-001939-103f541f4324`
Grouped report: `Docs/researches/groups/group-001939-103f541f4324_research.md`

## `sources/bpf-next/drivers/iio/buffer/industrialio-triggered-buffer.c`
Helper for attaching a kfifo buffer plus pollfunc to an IIO device. The critical API is `iio_triggered_buffer_setup_ext()`/`cleanup()` and its devm wrapper, which allocate a kfifo buffer, allocate `indio_dev->pollfunc`, set `setup_ops`, mark `INDIO_BUFFER_TRIGGERED`, and attach the buffer. Integration role is the standard trigger-buffer convenience layer used by several sensor drivers in this manifest; key risk is the explicit refusal to run if `indio_dev->buffer` is already populated, because cleanup assumes ownership of that buffer.
