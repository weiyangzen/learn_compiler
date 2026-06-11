# Research: sources/bpf-next/drivers/gnss/core.c

Source group: `group-001304-ca21238ba8ae`
Grouped report: `Docs/researches/groups/group-001304-ca21238ba8ae_research.md`

## `sources/bpf-next/drivers/gnss/core.c`
Purpose: common GNSS char-device core that manages `/dev/gnssN`, open/close reference counting, buffered reads, synchronous raw writes, poll support, sysfs type reporting, and uevent metadata.

Important symbols: `struct gnss_device` is not defined here but is the main object operated on by `gnss_allocate_device()`, `gnss_register_device()`, `gnss_deregister_device()`, and `gnss_insert_raw()`. The read path uses a 4096-byte `kfifo` plus `read_queue`; writes are chunked through `write_raw` using a 1024-byte staging buffer and gated by `GNSS_FLAG_HAS_WRITE_RAW`. `gnss_open()` / `gnss_release()` serialize device `ops->open/close` with `rwsem` and a `count` field.

Dependencies/integration: depends on `<linux/gnss.h>` for the public GNSS device API and is used by both serial and USB drivers. It creates a `gnss` class with a read-only `type` attribute and `GNSS_TYPE=` uevent variable.

Risks/study notes: disconnect handling is asymmetric by API: reads on disconnected devices return `0`, writes return `-EIO`, and later opens fail `-ENODEV`. `gnss_insert_raw()` assumes caller-side serialization and an already-open device; FIFO overflow just truncates via `kfifo_in()` return length.
