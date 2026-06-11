# Research: sources/bpf-next/fs/ubifs/compress.c

Source group: `group-003675-d08147bdaa47`
Grouped report: `Docs/researches/groups/group-003675-d08147bdaa47_research.md`

## `sources/bpf-next/fs/ubifs/compress.c`
Purpose: central UBIFS compression/decompression shim around the kernel async compression API. It normalizes buffer vs `folio` input/output, selects a compressor by UBIFS compression type, and falls back to raw copies when compression is disabled, ineffective, or fails.

Important symbols/configuration:
- `ubifs_compressors[]`: global compressor table indexed by `UBIFS_COMPR_*`.
- Static descriptors: `none_compr`, `lzo_compr`, `zlib_compr`, `zstd_compr`.
- `CONFIG_UBIFS_FS_LZO`, `CONFIG_UBIFS_FS_ZLIB`, `CONFIG_UBIFS_FS_ZSTD` decide whether `capi_name` is present and therefore whether the crypto API backend is actually allocatable.
- `ubifs_compress_common()` and `ubifs_decompress_common()` implement the real work for buffer and folio variants.
- `UBIFS_MIN_COMPR_LEN` and `UBIFS_MIN_COMPRESS_DIFF` gate whether compression is attempted and how much output shrinkage is required.

Dependencies/integration:
- Uses `crypto_alloc_acomp()`, `crypto_acomp_compress()`, `crypto_acomp_decompress()`, async request cloning, and folio-aware request setters from `<crypto/acompress.h>`.
- Uses highmem helpers `memcpy_from_folio()` / `memcpy_to_folio()`.
- Read path in `file.c` calls `ubifs_decompress_folio()` after optional decryption; write path elsewhere will feed compressed payloads into data nodes.

Risks:
- If a compression backend is not compiled in, decompression rejects the node with `-EINVAL`; on-disk data compressed with that type is unreadable in such a build.
- Compression silently degrades to `UBIFS_COMPR_NONE` on errors or poor compression ratio, so callers must honor the output `compr_type`.
- `ubifs_compress()`/`ubifs_compress_folio()` take `c` but do not use it here.

Study notes:
- The `-EAGAIN` path is important: stack request first, cloned request plus backlog/wait fallback second.
- `none_compr` is intentionally fake and never allocates a crypto transform.
