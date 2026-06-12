# Research: sources/gcc/gcc/lto-ltrans-cache.h

## Purpose
`lto-ltrans-cache.h` declares the `ltrans_file_cache` abstraction used to persist and reuse LTRANS artifacts across runs. It documents the intended lock discipline and the mapping between cached input files and generated output files.

## Important APIs/Data Structures
- `using checksum_t = std::array<uint8_t, 32>;`: checksum type used to key cache entries.
- `class ltrans_file_cache::item`: immutable input/output path pair plus checksum, mutable `last_used` age field, and an item `lockfile`.
- Constructor `ltrans_file_cache(const char *dir, const char *prefix, const char *suffix, size_t soft_cache_size)` configures cache naming and size policy.
- Public methods: `load_cache`, `save_cache`, `add_to_cache`, `get_item`, `try_prune`, `cleanup`, and `operator bool()` to test whether caching is enabled.
- Public synchronization fields: `creation_lock` and `deletion_lock`.
- Private storage includes `items`, `map_checksum`, `map_input`, `usage_counter`, `cache_prefix`, `cache_free_idx`, and `str_buffer`.

## Control Flow
The header mainly defines object structure rather than runtime logic. Its most important control-flow contract is in comments: callers must hold `creation_lock` or `deletion_lock` around `load_cache`/`save_cache`, must hold `creation_lock` during `add_to_cache` and `create_item`, and pruning requires `deletion_lock`. `operator bool()` provides a cheap branch for disabled-cache mode when `dir` is null.

## Dependencies
- Includes `lockfile.h` directly.
- Uses `std::array`, `std::string`, `std::vector`, and `std::map`, so including translation units must enable the GCC wrapper headers that provide these standard library components.

## Integration Points
- Defines the API boundary that `lto-ltrans-cache.cc` implements and that LTO driver code consumes.
- Exposes lock objects publicly, which means synchronization is delegated to users of the class rather than hidden internally.

## Risks
- Because synchronization is externalized, incorrect caller locking can corrupt cache metadata even if the class implementation itself is unchanged.
- `operator bool()` only checks `dir`, so a non-null cache directory does not guarantee that the filesystem state is usable.
- The header exposes raw owning pointers in internal containers, which keeps the ABI simple but makes lifecycle management sensitive to implementation changes.

## Test/Build Signals
- Compile-time signal is whether code including the header has the required standard-library support enabled.
- Runtime signal is indirect: correct lock usage and cache behavior in callers demonstrate that the class contract is being honored.
