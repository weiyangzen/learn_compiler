# Research: sources/bpf-next/include/linux/xz.h

Source group: `group-003824-6ed8a4e44876`
Grouped report: `Docs/researches/groups/group-003824-6ed8a4e44876_research.md`

## `sources/bpf-next/include/linux/xz.h`
- Purpose: public API for kernel/user standalone XZ decompression, plus a separate MicroLZMA decoder API.
- Important symbols: `enum xz_mode` selects `XZ_SINGLE`, `XZ_PREALLOC`, or `XZ_DYNALLOC`; `enum xz_ret` defines progress, end, format, memory, and corruption outcomes; `struct xz_buf` is the shared input/output cursor buffer.
- Main decoder API: opaque `struct xz_dec` with `xz_dec_init()`, `xz_dec_run()`, `xz_dec_reset()`, and `xz_dec_end()`. The comments are unusually detailed and define the behavioral contract for single-call vs multi-call decoding.
- MicroLZMA API: separate opaque `struct xz_dec_microlzma` with alloc/reset/run/end calls. It has tighter return semantics (`XZ_OK`, `XZ_STREAM_END`, `XZ_DATA_ERROR`) and special rules such as `b->out == NULL` support in `XZ_PREALLOC`.
- Configuration: `XZ_INTERNAL_CRC32` auto-selects standalone CRC32 support for non-kernel builds or boot-time use, exposing `xz_crc32_init()` and `xz_crc32()` only when needed.
- Dependencies: minimal type headers only; the API is intentionally usable both in-kernel and outside the kernel.
- Risks: mode semantics materially change memory behavior and error handling. `XZ_SINGLE` can leave output undefined on failure, while MicroLZMA `XZ_SINGLE` behaves like a limited multi-call mode. Incorrect `dict_max`, `dict_size`, or claimed compressed/uncompressed sizes can trigger data errors or infinite-loop risks if callers ignore the progress contract.
- Study notes: most of the “implementation” here is in the comments. When reviewing callers, verify they interpret `XZ_BUF_ERROR` and `XZ_OK` according to the selected mode and decoder family.
