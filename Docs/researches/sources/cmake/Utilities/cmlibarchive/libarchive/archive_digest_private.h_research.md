# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_digest_private.h

## Purpose
`archive_digest_private.h` defines the internal digest abstraction layer: provider-selection includes, per-algorithm context typedefs, feature macros, convenience dispatch macros, and the `struct archive_digest` vtable declaration.

## Important APIs/Data Structures
- Provider-inclusion logic for libc, libmd, CommonCrypto, mbedTLS, Nettle, OpenSSL, and Windows crypto APIs.
- Windows-specific `Digest_CTX` typedef for BCrypt or CryptoAPI-backed hashing.
- Per-algorithm opaque context typedefs:
  `archive_md5_ctx`, `archive_rmd160_ctx`, `archive_sha1_ctx`, `archive_sha256_ctx`, `archive_sha384_ctx`, `archive_sha512_ctx`.
- Feature macros:
  `ARCHIVE_HAS_MD5`, `ARCHIVE_HAS_RMD160`, `ARCHIVE_HAS_SHA1`, `ARCHIVE_HAS_SHA256`, `ARCHIVE_HAS_SHA384`, `ARCHIVE_HAS_SHA512`.
- Dispatch macros:
  `archive_md5_init/update/final`, and analogous macros for all other digests.
- Minimal vtable:
  `struct archive_digest` and `extern const struct archive_digest __archive_digest`.

## Control Flow
The header defines compile-time control flow rather than runtime logic. Build probes select provider headers and context types, then callers use per-algorithm macros that dispatch through `__archive_digest` at runtime.

## Dependencies
- Internal-build only, and it requires that `config.h` was included first via `__LIBARCHIVE_CONFIG_H_INCLUDED`.
- Depends on many optional external headers based on build configuration.
- Includes `archive_openssl_evp_private.h` when OpenSSL-backed digests are selected.

## Integration Points
- `archive_digest.c` implements the vtable declared here.
- Format/checksum code throughout libarchive includes this header to get algorithm availability macros and backend-agnostic digest calls.
- The cryptor layer is separate, but the Windows/OpenSSL/CommonCrypto ecosystems overlap at the build-configuration level.

## Risks
- The provider matrix is wide and platform-specific, so the typedef section is easy to break when adding new platforms or changing config probes.
- Incorrectly included headers or simultaneous incompatible provider selections can cause compile failures or ABI mismatches.
- Because unavailable algorithms typedef to `unsigned char`, callers must respect `ARCHIVE_HAS_*` rather than assuming every context type is usable.

## Test/Build Signals
- Strong compile-time guards (`#error` for missing `config.h`, provider exclusivity comments) make configuration mistakes visible early.
- `ARCHIVE_HAS_*` macros are the primary build/test signal for algorithm availability.
