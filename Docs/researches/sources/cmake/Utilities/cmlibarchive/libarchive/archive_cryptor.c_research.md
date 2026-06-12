# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_cryptor.c

## Purpose
`archive_cryptor.c` is libarchive's internal abstraction layer for password-based key derivation and AES-CTR encryption/decryption. It selects one backend among CommonCrypto, Windows CNG, mbedTLS, Nettle, OpenSSL, or a stub implementation, then exposes a uniform function table.

## Important APIs/Data Structures
- Always-built symbol: `__libarchive_cryptor_build_hack()`.
- Backend-independent exports collected in `const struct archive_cryptor __archive_cryptor`.
- Key derivation hook: backend-specific `pbkdf2_sha1(...)`.
- AES helpers:
  `aes_ctr_init()`, `aes_ctr_encrypt_counter()`, `aes_ctr_release()`,
  `aes_ctr_update()`, and internal `aes_ctr_increase_counter()` on non-stub builds.
- Context type `archive_crypto_ctx` comes from `archive_cryptor_private.h` and varies by backend.

## Control Flow
- Preprocessor selection chooses exactly one crypto backend or the stub path at compile time.
- `pbkdf2_sha1()` delegates to the selected library and returns `0`, `-1`, or `CRYPTOR_STUB_FUNCTION` depending on backend capability.
- AES init stores/allocates backend state and prepares a zero nonce and position marker.
- `aes_ctr_update()` performs CTR keystream generation block-by-block: increment counter, encrypt counter into `encr_buf`, XOR with input, and track partially consumed keystream bytes.
- Stub builds return `CRYPTOR_STUB_FUNCTION` for unsupported operations while still satisfying linkers via the build-hack symbol and exported function table.
- The final global `__archive_cryptor` table binds the chosen functions for both decryption and encryption call sites.

## Dependencies
- Includes `archive_platform.h`, `archive.h`, and `archive_cryptor_private.h`.
- Backend-specific dependencies are selected by macros:
  CommonCrypto, Windows `bcrypt`, mbedTLS, Nettle, or OpenSSL EVP.
- Uses standard memory helpers and platform allocation APIs where required.

## Integration Points
- Callers never invoke backend symbols directly; they go through macros in `archive_cryptor_private.h` that dispatch into `__archive_cryptor`.
- AES-CTR is exposed symmetrically for both decryption and encryption, but both sides share the same backend functions because CTR mode is XOR-symmetric.
- Password-based archive formats or encrypted streams use this layer to avoid scattering backend conditionals through format code.

## Risks
- Security-sensitive code depends on correct counter increment order and backend setup; a mismatch would corrupt data or weaken encryption.
- Backend coverage is broad and heavily preprocessor-driven, so compile-only bitrot on less common platforms is plausible.
- Some backends wipe keys/context thoroughly while others only partially zero state; cleanup consistency depends on the selected implementation.
- Stub builds compile cleanly but defer unsupported-crypto failures to runtime.

## Test/Build Signals
- The file is intentionally never empty because some toolchains dislike empty objects; `__libarchive_cryptor_build_hack()` is the build workaround.
- `_WIN32_WINNT`, `HAVE_BCRYPT_H`, `HAVE_LIBCRYPTO`, `HAVE_LIBNETTLE`, `HAVE_LIBMBEDCRYPTO`, and Apple macros are decisive build signals.
- Unsupported builds return `CRYPTOR_STUB_FUNCTION`, which gives downstream tests a clear runtime indicator that crypto was not compiled in.
