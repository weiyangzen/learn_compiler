# Research: sources/bpf-next/drivers/s390/block/dasd_eer.c

Source group: `group-003152-83fefa28f5c3`
Grouped report: `Docs/researches/groups/group-003152-83fefa28f5c3_research.md`

## `sources/bpf-next/drivers/s390/block/dasd_eer.c`

Purpose: misc character device for extended error reporting (EER) from ECKD DASD devices. It exposes a per-open ring buffer that receives opaque event records written by the DASD driver when fatal errors, PPRC events, no-path/out-of-space situations, or state changes occur.

Important symbols/configuration:
- Module parameter `eer_pages` controls per-reader buffer size in pages.
- Per-reader state: `struct eerbuffer` with page-backed ring buffer, `head/tail`, and `residual` tracking for partial reads.
- Ring-buffer primitives: `dasd_eer_get_free_bytes`, `dasd_eer_get_filled_bytes`, `dasd_eer_start_record`, `dasd_eer_write_buffer`, `dasd_eer_read_buffer`.
- Exported producer API: `dasd_eer_write`, `dasd_eer_snss`, `dasd_eer_enable`, `dasd_eer_disable`.
- Trigger encoders: `dasd_eer_write_standard_trigger`, `dasd_eer_write_snss_trigger`.
- Userspace interface: `dasd_eer_open`, `dasd_eer_read`, `dasd_eer_poll`, `dasd_eer_close`, `dasd_eer_fops`, misc device `dasd_eer`.

Dependencies:
- Depends on `dasd_int.h` for `dasd_device`, `dasd_ccw_req`, queueing, and flags.
- Uses ECKD opcode `DASD_ECKD_CCW_SNSS` and `DASD_ECKD_MAGIC` from `dasd_eckd.h`.
- Integrates with block/device lifecycle via `device->eer_cqr` and DASD device flags.

Integration role:
- This is an optional observability path. The ECKD driver can enable one preallocated SNSS request per device, and then push error/state-change records into every open reader’s private buffer.

Risks:
- Record eviction is destructive: if a reader is mid-record and the writer overwrites old data, `residual` becomes `-1` and the next read fails with `-EIO`.
- The buffer stores opaque blobs with only a length prefix and `"EOR"` trailer; compatibility depends on consumers understanding the exact trigger payload layout.
- Locking is split between a spinlock for buffer state and a mutex for the shared userspace staging buffer; partial-read behavior is correct but subtle.

Study notes:
- Read the buffer code first; the error-reporting logic is straightforward once the record format is clear.
- `dasd_eer_snss` is the only asynchronous trigger path; other trigger types write immediately from already-available state.
