# Research: sources/bpf-next/lib/zstd/zstd_decompress_module.c

Source group: `group-003994-ec6b14c4742b`
Grouped report: `Docs/researches/groups/group-003994-ec6b14c4742b_research.md`

## `sources/bpf-next/lib/zstd/zstd_decompress_module.c`
- Purpose: Linux-facing wrapper module around libzstd decompression APIs and shared error helpers.
- Important symbols: exports `zstd_is_error`, `zstd_get_error_code`, `zstd_get_error_name`, workspace estimators, static/dynamic DCtx/DDict creation, one-shot decompression, streaming decompression, and frame-inspection helpers (`zstd_find_frame_compressed_size`, `zstd_get_frame_header`).
- Dependencies: kernel module infrastructure, `<linux/zstd.h>`, and `common/zstd_deps.h`.
- Integration role: module ABI for in-kernel users of decompression. The comment notes `zstd_compress` depends on `zstd_decompress`, so common helpers live here from the consumer’s perspective.
- Risks: wrappers are straightforward, but `zstd_init_dstream()` ignores its `max_window_size` argument except for API shape, so callers must not assume local validation here.
- Study notes: useful as the public entrypoint map from kernel APIs to underlying libzstd calls.
