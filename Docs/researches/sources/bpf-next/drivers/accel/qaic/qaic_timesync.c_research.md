# Research: sources/bpf-next/drivers/accel/qaic/qaic_timesync.c

Source group: `group-001015-f05e5d6d1fde`
Grouped report: `Docs/researches/groups/group-001015-f05e5d6d1fde_research.md`

## `sources/bpf-next/drivers/accel/qaic/qaic_timesync.c`
- Purpose: implements two QAIC time-sync MHI protocols: periodic host-to-device offset updates and boot-time request/ack exchange.
- Important symbols/configuration: `timesync_delay_ms`, `QTIMER_REG_OFFSET`, `QAIC_TIMESYNC_SIGNATURE`, qtimer-to-microsecond conversion macro, periodic channel state `struct mqts_dev`, and boot-time response worker types.
- Dependencies: MHI `QAIC_TIMESYNC_PERIODIC` and `QAIC_TIMESYNC` channels, device BAR access for qtimer reads, timer API, workqueues, and `qdev->qts_wq`.
- Integration role: keeps device time aligned to host UTC by sending either absolute current time or UTC-minus-device-qtimer offset, depending on protocol.
- Risks: periodic path uses a single in-flight buffer protected only by `atomic_t`; `mhi_queue_buf(..., -EAGAIN)` is treated specially; `qaic_boot_timesync_worker()` requeues receive buffers before processing to avoid gaps.
