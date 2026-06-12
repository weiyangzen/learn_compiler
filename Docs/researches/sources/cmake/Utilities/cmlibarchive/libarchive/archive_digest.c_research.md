# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_digest.c

## Purpose
`archive_digest.c` implements libarchive's internal message-digest abstraction for MD5, RIPEMD160, SHA1, SHA256, SHA384, and SHA512 across many possible providers. It hides backend differences behind a single function table.

## Important APIs/Data Structures
- Windows helper path:
  `win_crypto_init()`, `win_crypto_Update()`, `win_crypto_Final()` for BCrypt or legacy CryptoAPI.
- Per-algorithm backends:
  `__archive_md5init/update/final`,
  `__archive_ripemd160init/update/final`,
  `__archive_sha1init/update/final`,
  `__archive_sha256init/update/final`,
  `__archive_sha384init/update/final`,
  `__archive_sha512init/update/final`.
- Exported dispatch table: `const struct archive_digest __archive_digest`.

## Control Flow
- Preprocessor selection chooses one implementation branch per algorithm from libc/libmd/libSystem/Windows/mbedTLS/Nettle/OpenSSL or a stub failure branch.
- Each algorithm exposes a uniform init -> update -> final triplet that adapts to the chosen provider's naming, allocation, and cleanup rules.
- OpenSSL paths allocate `EVP_MD_CTX` objects lazily and free them on finalization; some finalizers tolerate empty contexts because other libarchive code finalizes opportunistically.
- Windows paths use shared helper functions so algorithm-specific wrappers only choose the provider algorithm ID and output length.
- The file ends by assembling all selected implementations into `__archive_digest`, which callers use indirectly through macros in the private header.

## Dependencies
- Includes `archive_platform.h`, `archive.h`, and `archive_digest_private.h`.
- Backend-specific dependencies come from macros resolved in the private header: libc headers, libmd, CommonCrypto, Windows crypto APIs, mbedTLS, Nettle, or OpenSSL EVP.
- Enforces a build invariant that OpenSSL and libmd should not both be selected simultaneously.

## Integration Points
- Internal callers use macros like `archive_sha256_init()` and `archive_md5_update()` from `archive_digest_private.h`, which dispatch into `__archive_digest`.
- Archive formats that need checksums or content digests depend on this indirection rather than binding to one provider.
- The comment references `archive_write_set_format_xar.c` as a caller with empty-context finalization behavior, showing direct integration with XAR-writing code.

## Risks
- The large provider matrix increases maintenance cost and the chance of configuration-specific regressions.
- Some branches return `ARCHIVE_FAILED` while others return `ARCHIVE_FATAL` for provider errors; callers must treat both carefully.
- The OpenSSL compatibility hack around empty contexts masks a misuse elsewhere, so behavior is intentionally tolerant rather than perfectly strict.
- Cryptographic correctness depends on provider semantics and version-specific APIs, especially for mbedTLS 2.x vs 3.x and Windows BCrypt availability.

## Test/Build Signals
- The file encodes an explicit provider preference order from libc through OpenSSL.
- Multiple version/availability guards (`MBEDTLS_VERSION_NUMBER`, `_WIN32_WINNT`, `HAVE_BCRYPT_H`) are central build signals.
- Stub branches still compile when an algorithm is unavailable, allowing feature tests to key off `ARCHIVE_HAS_*` macros from the private header.
