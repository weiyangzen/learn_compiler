# Research: sources/cmake/Utilities/cmlibrhash/librhash/algorithms.h

## Purpose
Declares librhash’s algorithm metadata model, callback signatures, registry globals, and lookup/initialization helpers.

## Important APIs/data structures
- Metadata structs:
  - `rhash_info`
  - `rhash_hash_info`
  - `rhash_vector_item`
  - `rhash_context_ext`
- Callback typedefs:
  - `pinit_t`
  - `pupdate_t`
  - `pfinal_t`
  - `pcleanup_t`
- Registry globals:
  - `rhash_hash_info_default`
  - `rhash_info_table`
  - `rhash_info_size`
  - `rhash_uninitialized_algorithms`
  - algorithm-specific `info_*` objects
- Public functions:
  - `rhash_init_algorithms(unsigned mask)`
  - `rhash_info_by_id(unsigned hash_id)`
  - optional import/export helpers when `NO_IMPORT_EXPORT` is not set
- Optional OpenSSL method abstraction:
  - `rhash_hashing_methods`
  - `enum rhash_methods_type`
  - `rhash_load_sha1_methods(...)`

## Control flow
The header itself has no runtime flow, but it defines the generic dispatch model used by librhash: a context may carry a vector of active algorithms, each described by `rhash_hash_info`, which pairs metadata with concrete init/update/final/cleanup callbacks and digest offsets.

## Dependencies
- Includes `rhash.h`, `byte_order.h`, and `<stddef.h>`.
- The import/export declarations are suppressed in this repository build because `NO_IMPORT_EXPORT` is set in CMake.

## Integration points
- Shared by the algorithm registry, core context-management code, and individual hash implementations.
- `rhash_context_ext` extends the base `rhash_context` type declared elsewhere, making this header central to multi-hash execution.

## Risks
- Registry tables and `RHASH_HASH_COUNT` must stay aligned with the external algorithm ID bit assignments in `rhash.h`.
- Preprocessor-controlled optional features mean the apparent API surface can vary substantially across builds.

## Test/build signals
- Build signal: C and C++ compatibility are handled through `extern "C"`.
- Runtime-related signal: fields like `digest_diff`, `flags`, and `state` show that the registry is designed for both formatting and multi-algorithm execution, not only one-off hashing.
