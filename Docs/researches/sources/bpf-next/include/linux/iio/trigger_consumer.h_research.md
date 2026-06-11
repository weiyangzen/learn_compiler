# Research: sources/bpf-next/include/linux/iio/trigger_consumer.h

Source group: `group-003765-66debb9ff045`
Grouped report: `Docs/researches/groups/group-003765-66debb9ff045_research.md`

## `sources/bpf-next/include/linux/iio/trigger_consumer.h`
Purpose: consumer-side API for attaching poll handlers to IIO triggers.  
Important symbols: `struct iio_poll_func`, `iio_alloc_pollfunc()`, `iio_pollfunc_store_time()`, `iio_trigger_notify_done()`.  
Dependencies/integration: used by buffered/event-driven IIO drivers; poll funcs combine top-half time capture and threaded data acquisition.  
Risks/study notes: callbacks run in IRQ context constraints dictated by `type`; timestamp capture in `iio_poll_func.timestamp` is a key detail for low-latency sampling.
