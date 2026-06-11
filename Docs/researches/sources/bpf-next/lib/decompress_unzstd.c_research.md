# Research: sources/bpf-next/lib/decompress_unzstd.c

Source group: `group-003968-70edf319f575`
Grouped report: `Docs/researches/groups/group-003968-70edf319f575_research.md`

## `sources/bpf-next/lib/decompress_unzstd.c`
- Purpose: ZSTD decompression wrapper supporting single-buffer and streaming/callback use cases.
- Important symbols: `handle_zstd_error`, `decompress_single`, `__unzstd`, wrapper `unzstd` or `__decompress`, and constants `ZSTD_WINDOWSIZE_MAX`, `ZSTD_IOBUF_SIZE`.
- Dependencies/configuration: preboot mode includes `xxhash.c` and `zstd/decompress_sources.h`; runtime code uses `<linux/zstd.h>` and preboot allocators.
- Integration role: fast path uses `zstd_find_frame_compressed_size()` plus `zstd_decompress_dctx()` when whole buffers are present; streaming path reads the frame header to size the window/workspace, then drives `zstd_decompress_stream()` with optional flush callbacks.
- Risks/study notes: memory usage depends on advertised window size and can be large; error mapping intentionally collapses many zstd statuses into generic corruption messages.
