# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_crc32.h

## Purpose
`archive_crc32.h` provides a fallback `crc32()` implementation used when zlib is unavailable. Its main documented role is enabling CRC validation for uncompressed ZIP archives without depending on an external compression library.

## Important APIs/Data Structures
- Single internal static function: `crc32(unsigned long crc, const void *_p, size_t len)`.
- Internal static state:
  `crc_tbl_inited` and `crc_tbl[256]` for lazy polynomial table initialization.

## Control Flow
- If the input pointer is `NULL`, the function returns `0`, matching drop-in compatibility expectations.
- On first use, it builds the 256-entry CRC lookup table using the standard reflected polynomial `0xedb88320UL`.
- It XORs the incoming CRC with `0xffffffffUL`, processes eight bytes per iteration for a modest speed win, then consumes any remainder byte-by-byte and XORs the result again before returning.

## Dependencies
- Internal-only guard via `__LIBARCHIVE_BUILD`.
- Only includes `stddef.h`; the implementation is otherwise self-contained.

## Integration Points
- Intended as a source-compatible replacement for zlib's `crc32()`, so callers can use the same name regardless of whether zlib support is compiled in.
- Particularly relevant to ZIP-reading paths that must validate data integrity even when decompression support is absent.

## Risks
- Lazy static initialization is not synchronized, so concurrent first calls from multiple threads could race while populating `crc_tbl`.
- Performance is intentionally lower than zlib's optimized implementation, which may matter for large archive scans.
- Being a header-defined `static` function duplicates code into each translation unit that includes it.

## Test/Build Signals
- The file comment explicitly documents expected performance relative to zlib, which is a build-time fallback signal rather than a primary implementation path.
- No embedded test harness is present; correctness is expected to be validated indirectly by archive format tests that depend on CRC checks.
