# Research: sources/cmake/Utilities/cmlibrhash/librhash/algorithms.c

## Purpose
Defines the bundled librhash algorithm registry: metadata for each supported hash, the table that maps algorithm IDs to init/update/final callbacks and context sizes, and lightweight initialization/query helpers.

## Important APIs/data structures
- Global state:
  - `unsigned rhash_uninitialized_algorithms`
  - `rhash_hash_info* rhash_info_table`
  - `int rhash_info_size`
- Algorithm metadata objects such as `info_md5`, `info_sha1`, `info_sha224`, `info_sha256`, `info_sha384`, `info_sha512`, `info_sha3_*`.
- Main registry table: `rhash_hash_info rhash_hash_info_default[RHASH_HASH_COUNT]`.
- Exported functions:
  - `rhash_init_algorithms(unsigned mask)`
  - `const rhash_info* rhash_info_by_id(unsigned hash_id)`
- Large portions of the upstream registry are compiled out with `#if 0` in this bundled subset.

## Control flow
At load time the file defines static metadata and callback mappings for enabled algorithms. `rhash_init_algorithms()` currently validates a bit-position assumption about `RHASH_ALL_HASHES`, optionally initializes generated GOST tables when compiled in, and clears the `rhash_uninitialized_algorithms` mask. `rhash_info_by_id()` sanitizes the requested bitmask to require exactly one selected algorithm and then indexes `rhash_info_table` using `rhash_ctz()`.

The rest of the file is mostly static table assembly: helper macros (`dgshft`, `ini`, `upd`, `fin`) compute digest offsets and function pointers so the runtime can allocate and drive per-algorithm contexts generically.

## Dependencies
- Includes `algorithms.h`, `byte_order.h`, `rhash.h`, and enabled hash headers such as `md5.h`, `sha1.h`, `sha256.h`, `sha512.h`, and `sha3.h`.
- Optional dependencies on OpenSSL and GOST generation are gated by preprocessor macros.

## Integration points
- Supplies the registry consumed by higher-level librhash context management in files outside this subset, especially `rhash.c`.
- Digest-size, context-size, and function-pointer data here must align with the concrete algorithm implementations like `md5.c`.

## Risks
- The bundled subset intentionally disables many upstream algorithms with `#if 0`; changing `RHASH_HASH_COUNT` or algorithm IDs elsewhere without updating this table would desynchronize registry indexing.
- `rhash_info_by_id()` assumes a one-hot bitmask; callers passing combined IDs get `NULL`.
- Optional OpenSSL/GOST hooks remain structurally present, so build-flag changes can alter registry semantics significantly.

## Test/build signals
- Build signal: the file is heavily preprocessor-driven, with this vendored copy trimming the upstream algorithm set.
- Runtime signals: `assert(1 == (RHASH_ALL_HASHES >> (RHASH_HASH_COUNT - 1)))` verifies table/index assumptions; `rhash_uninitialized_algorithms` tracks whether one-time initialization remains pending.
