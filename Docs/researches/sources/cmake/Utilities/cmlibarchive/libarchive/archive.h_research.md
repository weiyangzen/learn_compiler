# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive.h

## Purpose
`archive.h` is libarchive's main public API contract. It defines versioning macros, portable integer and ssize types, status/result codes, filter and format identifiers, extraction behavior flags, callback signatures, and the public function prototypes for read, write, read-disk, write-disk, match, and generic utility/error APIs. This header is explicitly designed for external consumers rather than libarchive internals.

## Important APIs/Data Structures
- Forward declarations: `struct archive`, `struct archive_entry`.
- Version surface: `ARCHIVE_VERSION_NUMBER`, `archive_version_number()`, `archive_version_string()`, `archive_version_details()`, dependency version queries such as `archive_openssl_version()`.
- Portable typedefs/macros: `la_int64_t`, `la_uint64_t`, `la_ssize_t`, `__LA_TIME_T`, `__LA_DEV_T`, `__LA_DECL`, `__LA_PRINTF`.
- Result/status codes: `ARCHIVE_EOF`, `ARCHIVE_OK`, `ARCHIVE_RETRY`, `ARCHIVE_WARN`, `ARCHIVE_FAILED`, `ARCHIVE_FATAL`.
- Read APIs: `archive_read_new()`, support-registration APIs, callback setters, `archive_read_open*()`, `archive_read_next_header*()`, `archive_read_data*()`, option/passphrase APIs, cleanup APIs.
- Write APIs: `archive_write_new()`, filter/format setters, `archive_write_open*()`, `archive_write_header()`, `archive_write_data*()`, option/passphrase APIs, cleanup APIs.
- Disk APIs: `archive_write_disk_*`, `archive_read_disk_*` for filesystem extraction/traversal.
- Matching/utilities: `archive_match_*`, `archive_free()`, filter position APIs, error accessors, date parsing, string sorting.

## Control Flow
This file does not implement behavior; it defines the call graph entry points that external code must follow. Typical control flow is constructor -> support/option registration -> open -> iterate headers/data -> close/free. For extraction and disk writing, flags declared here steer later internal branches in write-disk and read-disk implementations.

## Dependencies
- Standard headers only: `sys/stat.h`, `stddef.h`, `stdio.h`, conditional `time.h`, `inttypes.h`, `unistd.h`.
- Build/platform logic relies on compiler and OS predefined macros rather than internal `config.h` probes, preserving public-header stability.
- Android-specific large-file support is conditionally enabled only when building libarchive itself.

## Integration Points
- All higher-level libarchive modules consume this ABI, including ACL, digest, cryptor, disk ACL, and format/filter implementations.
- `archive_entry.h` must stay version-synchronized; the header comments call out that `ARCHIVE_VERSION_NUMBER` must match.
- Consumers compile against this header while the runtime library may expose a different implementation version, so the version query functions are an explicit compatibility check.

## Risks
- ABI drift is high risk: changing typedef sizes, declaration visibility, or numeric constants would break callers.
- The large deprecated compatibility surface means old names and aliases must remain coherent.
- Platform-specific integer and `ssize_t` selection is delicate, especially on Windows, legacy compilers, and future 4.x transitions where `time_t`/`dev_t` handling changes.

## Test/Build Signals
- Compile-time assertions are indirect: comments note consistency requirements with `archive_entry.h`, and public typedef logic is heavily preprocessor-driven.
- Visibility/import-export behavior is determined by `__LIBARCHIVE_BUILD`, `LIBARCHIVE_STATIC`, and Windows/compiler macros.
- The header embeds the current public version tuple (`3008006`, `"3.8.6"`), which is a build signal for downstream compatibility checks.
