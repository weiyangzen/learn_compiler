# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_cryptor_private.h

## Purpose
`archive_cryptor_private.h` defines libarchive's internal crypto abstraction types, backend-specific `archive_crypto_ctx` layouts, dispatch macros, and the `struct archive_cryptor` vtable consumed by archive code.

## Important APIs/Data Structures
- Always-present declaration: `__libarchive_cryptor_build_hack()`.
- Backend-selection macros such as `ARCHIVE_CRYPTOR_USE_Apple_CommonCrypto`, `ARCHIVE_CRYPTOR_USE_CNG`, `ARCHIVE_CRYPTOR_USE_MBED`, `ARCHIVE_CRYPTOR_USE_NETTLE`, `ARCHIVE_CRYPTOR_USE_OPENSSL`, `ARCHIVE_CRYPTOR_USE_WINCRYPT`.
- Backend-dependent `archive_crypto_ctx` definitions:
  CommonCrypto, Windows CNG, mbedTLS, Nettle, OpenSSL, or fallback `int`.
- Dispatch macros:
  `archive_pbkdf2_sha1(...)`,
  `archive_decrypto_aes_ctr_*`,
  `archive_encrypto_aes_ctr_*`.
- `CRYPTOR_STUB_FUNCTION` constant and `struct archive_cryptor` function-pointer table.

## Control Flow
The header routes compile-time feature probes into one concrete context type and one vtable layout. Callers use the macros, which dereference `__archive_cryptor` and remain agnostic about which provider was selected.

## Dependencies
- Internal-build only.
- Pulls in backend headers conditionally: CommonCrypto, `bcrypt.h`, mbedTLS headers, Nettle headers, or `archive_openssl_evp_private.h`.
- Uses build configuration macros like `HAVE_BCRYPT_H`, `_WIN32_WINNT`, and library availability probes.

## Integration Points
- `archive_cryptor.c` fills the declared `__archive_cryptor` table.
- Archive format code interacts with the abstraction through the macros declared here, not backend APIs.
- The digest layer and Windows fallback logic are adjacent concerns but separate; this header only covers PBKDF2 and AES-CTR.

## Risks
- The context type changes shape per backend, so any caller assuming a fixed layout would break immediately.
- Fallback selection for Windows is subtle because BCrypt and older WinCrypt capabilities are split across OS version macros.
- Stub mode compiles successfully while offering limited runtime capability, so feature detection must not rely on presence of this header alone.

## Test/Build Signals
- The extensive preprocessor matrix is itself the main build signal.
- `CRYPTOR_STUB_FUNCTION` gives tests and callers a stable unsupported-feature sentinel.
