# Research: sources/cmake/Utilities/cmlibrhash/librhash/md5.c

## Purpose
Implements the MD5 hash algorithm for bundled librhash, including context initialization, streaming updates, block compression, and final digest emission.

## Important APIs/data structures
- Exported functions:
  - `rhash_md5_init(md5_ctx* ctx)`
  - `rhash_md5_update(md5_ctx* ctx, const unsigned char* msg, size_t size)`
  - `rhash_md5_final(md5_ctx* ctx, unsigned char* result)`
- Internal compression function: `rhash_md5_process_block(unsigned state[4], const unsigned* x)`.
- Round macros:
  - `MD5_F`, `MD5_G`, `MD5_H`, `MD5_I`
  - `MD5_ROUND1..4`

## Control flow
`rhash_md5_init()` zeroes the context and seeds the four-word MD5 state. `rhash_md5_update()` accumulates message length, fills partial blocks in `ctx->message`, processes full 64-byte blocks directly from the input when alignment and endianness allow, or via `le32_copy()` into the local buffer otherwise, then stores leftovers for the next call. `rhash_md5_final()` appends the MD5 `0x80` padding bit, zero-pads to leave room for the 64-bit message length, compresses one or two final blocks as needed, and exports the 16-byte digest in little-endian form when `result` is non-null.

## Dependencies
- Includes `<string.h>`, `byte_order.h`, and `md5.h`.
- Relies on endian helpers/macros like `le32_copy()` and `ROTL32()`.

## Integration points
- Registered in `algorithms.c` through `rhash_hash_info_default` and `info_md5`.
- Higher-level librhash context code can drive it either alone or as one member of a multi-hash vector.

## Risks
- MD5 is legacy cryptography; this file is correct-by-construction code, but the algorithm itself should not be treated as secure for collision-resistant uses.
- The update path has multiple fast/slow loading branches; endian/alignment regressions there would silently alter digests.
- Finalization assumes `ctx->length` counts bytes and converts to bit length with 32-bit word splits; changing context types would require coordinated updates.

## Test/build signals
- Build signal: plain portable C implementation with no optional external dependencies.
- Runtime-related signal: `result` may be `NULL` in `rhash_md5_final()`, which higher-level cleanup/export code may rely on.
