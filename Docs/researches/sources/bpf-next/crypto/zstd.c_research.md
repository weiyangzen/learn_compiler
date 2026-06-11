# Research: sources/bpf-next/crypto/zstd.c

Source group: `group-000976-3ac0432afebe`
Grouped report: `Docs/researches/groups/group-000976-3ac0432afebe_research.md`

## `sources/bpf-next/crypto/zstd.c`
- Purpose: asynchronous compression (`acomp`) wrapper for Zstandard, supporting streaming compression and decompression over scatterlists.
- Important symbols: `struct zstd_ctx` with shared compression/decompression workspace, stream pool `zstd_streams`, `zstd_compress[_one]`, `zstd_decompress[_one]`, and registered `acomp_alg zstd_acomp`.
- Dependencies/integration: uses kernel Zstd APIs (`zstd_init_cstream`, `zstd_compress_stream`, `zstd_end_stream`, `zstd_init_dstream`, etc.) plus `acomp_walk_*` helpers. Stream contexts are allocated through `crypto_acomp_alloc_streams()`.
- Risks: maximum supported window/input size is capped at `2^18` via `ZSTD_MAX_WINDOWLOG`; larger frames may fail. Error translation is coarse (`-EINVAL`, `-EIO`, `-ENOSPC`). Global stream-pool initialization is mutex-protected, but steady-state stream use relies on `crypto_acomp_lock_stream_bh()`.
- Study notes: there is a fast path for fully contiguous single-segment src+dst (`*_one` helpers). Workspace is a flexible array sized to the max of compression and decompression stream bounds.
