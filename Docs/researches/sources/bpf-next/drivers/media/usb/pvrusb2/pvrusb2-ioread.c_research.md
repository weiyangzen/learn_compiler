# Research: sources/bpf-next/drivers/media/usb/pvrusb2/pvrusb2-ioread.c

Source group: `group-002266-1bebcb75a311`
Grouped report: `Docs/researches/groups/group-002266-1bebcb75a311_research.md`

## `sources/bpf-next/drivers/media/usb/pvrusb2/pvrusb2-ioread.c`
- Purpose: user-read helper that sits atop `pvr2_stream`, manages a fixed buffer set, optional sync-key search, and safe copying to userspace.
- Important symbols/configuration: `BUFFER_COUNT` = 32, `BUFFER_SIZE` = page-aligned `0x4000`; `struct pvr2_ioread`; setup/start/stop helpers; sync-key state machine (`sync_state`, `sync_buf_offs`, `sync_trashed_count`); read path `pvr2_ioread_read`.
- Dependencies: stream/buffer layer, userspace copy API, mutexes, memory allocation.
- Integration role: converts asynchronous stream buffers into a pull-based read interface suitable for file operations elsewhere in the driver.
- Risks: buffering policy delays output until half the pool is filled; this trades latency for smoother delivery. Sync-key filtering can discard leading data intentionally. Errors during requeue stop the reader and lose in-flight data.
- Study notes: distinguish transport state (`enabled`) from flow gating (`spigot_open`, `stream_running`) and from sync replay state (`sync_state == 2` repeats the sync key back into the client stream).
