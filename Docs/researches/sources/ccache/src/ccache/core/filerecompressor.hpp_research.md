# Research: sources/ccache/src/ccache/core/filerecompressor.hpp

## Purpose
`filerecompressor.hpp` declares the `FileRecompressor` utility used to rewrite cache files at different compression settings while tracking aggregate size metrics.

## Important APIs/data structures
- `class FileRecompressor`
  - `enum class KeepAtime { yes, no };`
  - `DirEntry recompress(const util::DirEntry& dir_entry, std::optional<int8_t> level, KeepAtime keep_atime);`
  - `uint64_t content_size() const;`
  - `uint64_t old_size() const;`
  - `uint64_t new_size() const;`
- Internal counters:
  - `std::atomic<uint64_t> m_content_size`
  - `std::atomic<uint64_t> m_old_size`
  - `std::atomic<uint64_t> m_new_size`

## Control flow
- The header defines a stateful worker object that can process multiple files and report cumulative statistics.
- `KeepAtime` communicates whether timestamp restoration should preserve atime as well as mtime for the caller’s maintenance scenario.

## Dependencies
- Includes `util/direntry.hpp`, atomics, integer types, and `optional`.

## Integration points
- Intended for cache-maintenance code that needs to trim or normalize storage compression while measuring savings.
- Depends on `DirEntry` as the standard metadata wrapper for filesystem files in ccache.

## Risks
- The API implies side effects on files in place, so callers must ensure they do not race with other readers/writers in unsafe ways.
- Atomics make metric reads thread-safe, but the class does not by itself serialize file operations on the same path.

## Test/build signals
- The explicit metrics API invites tests that verify size accounting across multiple recompression calls.
- Header changes would directly affect maintenance and admin code paths that batch-process cache entries.
