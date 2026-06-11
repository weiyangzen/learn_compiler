# Research: sources/bpf-next/drivers/iio/buffer/kfifo_buf.c

Source group: `group-001939-103f541f4324`
Grouped report: `Docs/researches/groups/group-001939-103f541f4324_research.md`

## `sources/bpf-next/drivers/iio/buffer/kfifo_buf.c`
Software FIFO buffer implementation for IIO using `kfifo`. Important symbols are `struct iio_kfifo`, update/reallocation paths (`update_needed`, `iio_request_update_kfifo()`), and standard buffer ops for store/read/write/remove/data_available/space_available. It integrates as the default software and triggered buffer backend; study risks are user-lock serialization around FIFO access, deferred reallocation semantics when length or bytes-per-datum change, and the fact that `kfifo_len()`/`kfifo_avail()` are byte-count oriented rather than sample-count labeled in comments.
