# Research: sources/cmake/Utilities/cmlibrhash/librhash/md5.h

## Purpose
Declares the MD5 context structure and the init/update/final API used by bundled librhash.

## Important APIs/data structures
- Constants:
  - `md5_block_size`
  - `md5_hash_size`
- `typedef struct md5_ctx` with:
  - `message[16]` buffered 512-bit block
  - `length` processed-byte counter
  - `hash[4]` current internal state
- Functions:
  - `rhash_md5_init(md5_ctx* ctx)`
  - `rhash_md5_update(md5_ctx* ctx, const unsigned char* msg, size_t size)`
  - `rhash_md5_final(md5_ctx* ctx, unsigned char* result)`

## Control flow
No implementation logic here; the header defines the streaming contract expected by the algorithm registry and higher-level hash context code.

## Dependencies
- Includes `ustd.h`.

## Integration points
- Implemented by `md5.c`.
- Referenced by `algorithms.c` to describe context size, digest offset, and callback pointers for MD5.

## Risks
- Because the header exposes the concrete context layout, any ABI-changing modification would affect the registry’s `sizeof(md5_ctx)` and digest-offset calculations.

## Test/build signals
- Build signal: C++ linkage guards are present.
- Runtime-related signal: the explicit `md5_block_size` and `md5_hash_size` constants support generic buffer sizing in higher layers.
