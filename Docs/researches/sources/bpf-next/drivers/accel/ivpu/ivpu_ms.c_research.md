# Research: sources/bpf-next/drivers/accel/ivpu/ivpu_ms.c

Source group: `group-001014-f382bbd3799d`
Grouped report: `Docs/researches/groups/group-001014-f382bbd3799d_research.md`

## `sources/bpf-next/drivers/accel/ivpu/ivpu_ms.c`
- Purpose: userspace metric-streamer control path, including stream start/stop, buffer rotation, data copying, info query, and per-file cleanup.
- Important symbols: `struct ivpu_ms_instance` tracks one metric-group mask, double-buffer state, and leftover unread bytes; `ivpu_ms_start_ioctl()` sizes a global BO using FW-reported `sample_size`; `copy_samples_to_user()` swaps active/inactive buffers on each update; `ivpu_ms_cleanup_all()` tears down all file instances during reset/recovery.
- Dependencies: runtime PM, BO allocation/mapping, JSM metric-streamer commands, per-file `ms_lock` and instance list.
- Integration role: translates the JSM metric-streaming ABI into a DRM ioctl model with persistent per-open instances and host-side buffering.
- Risks: no explicit synchronization with asynchronous FW metric notifications is visible here; user-copy path depends on `leftover_*` bookkeeping staying consistent; `ivpu_ms_get_info_ioctl()` does not runtime-resume the device before direct JSM use, unlike other ioctls.
- Study notes: buffer size is `read_period_samples * sample_size * 2 * 2`, page-aligned, and capped by global VPU range size; querying data size with `buffer_size == 0` is a supported fast path.
