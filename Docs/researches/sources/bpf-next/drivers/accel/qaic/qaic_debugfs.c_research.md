# Research: sources/bpf-next/drivers/accel/qaic/qaic_debugfs.c

Source group: `group-001015-f05e5d6d1fde`
Grouped report: `Docs/researches/groups/group-001015-f05e5d6d1fde_research.md`

## `sources/bpf-next/drivers/accel/qaic/qaic_debugfs.c`
- Purpose: exposes debugfs views for QAIC boot logs and DBC FIFO state, and implements an MHI logging-channel consumer for boot messages.
- Important symbols/configuration: bootlog pool/page sizes (`BOOTLOG_POOL_SIZE`, `BOOTLOG_MSG_SIZE`), per-device bootlog page list, debugfs files `bootlog`, `fifo_size`, `queued`, and MHI driver `qaic_bootlog_mhi_driver`.
- Dependencies: debugfs/seq_file, `qaic_data_get_fifo_info()`, MHI `QAIC_LOGGING` channel, workqueue-driven log persistence, and `qdev->bootlog` state.
- Integration role: turns async firmware logs into persistent in-kernel pages readable from debugfs and provides lightweight queue observability per DBC.
- Risks: bootlog storage is append-only until reset, dropped messages are silently possible if page allocation or MHI requeue fails, and `memcpy(log, msg, len)` intentionally copies from the struct start, so correctness depends on `str` being the first field.
