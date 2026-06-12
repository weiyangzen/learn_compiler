# Research: sources/cmake/Utilities/cmlibrhash/librhash/rhash.h

## Purpose
`rhash.h` defines the public LibRHash API exposed to the rest of CMake. It declares supported hash IDs, the base context type, low-level and high-level hashing entry points, digest-printing helpers, and the message API for advanced control.

## Important APIs/Data Structures
- `enum rhash_ids` exposes the enabled hash families for this vendored build: `MD5`, `SHA1`, `SHA224`, `SHA256`, `SHA384`, `SHA512`, and the SHA-3 variants.
- `struct rhash_context` stores the public fields `msg_size` and `hash_id`; callers only manipulate it through the opaque `rhash` pointer typedef.
- High-level APIs: `rhash_msg()`, `rhash_file()`, and `rhash_wfile()` on Windows.
- Low-level APIs: `rhash_init[_multi]()`, `rhash_update()`, `rhash_file_update()`, `rhash_final()`, `rhash_reset()`, `rhash_free()`, `rhash_set_callback()`, `rhash_export()`, and `rhash_import()`.
- Introspection/formatting APIs: `rhash_count()`, `rhash_get_digest_size()`, `rhash_get_hash_length()`, `rhash_get_name()`, `rhash_get_magnet_name()`, `rhash_print_bytes()`, `rhash_print()`, and `rhash_print_magnet()`.
- `rhash_transmit()` plus `RMSG_*` constants form a generic message channel for cancellation and OpenSSL-related configuration.

## Control Flow
- The header defines the intended lifecycle: initialize the library, create a context, feed updates or files, finalize, read/print digests, then reset or free.
- It also documents the alternate single-call path where `rhash_msg()` or `rhash_file()` wraps the whole lifecycle internally.
- Advanced callers can bypass direct fields and use message macros such as `rhash_cancel()`, `rhash_get_finalized()`, and `rhash_set_autofinal()` for stateful behavior.

## Dependencies
- Includes `<stdio.h>` for `FILE`.
- Depends on integer types and portability macros supplied indirectly by implementation headers such as `ustd.h`.
- The declared formatting flags and magnet helpers assume corresponding encoder implementations in the library.

## Integration Points
- This is the only file consumers should need to include for LibRHash usage.
- The hash ID constants are the contract shared with algorithm registry code in `rhash.c` and its metadata tables.
- The message API is the escape hatch used by callers that need direct sub-context access or OpenSSL plugin control.

## Risks
- The enabled algorithm set is intentionally reduced from upstream's larger catalog; callers ported from full LibRHash may reference unsupported IDs.
- `rhash_init()` still accepts deprecated bitwise unions for multiple algorithms, which can preserve legacy callers but complicates assumptions about single-hash contexts.
- The message API is loosely typed and easy to misuse because parameters are `rhash_uptr_t`.

## Test/Build Signals
- Windows-specific APIs and DLL decoration are part of the surface area and need platform coverage.
- Public comments document deprecated behavior and optional OpenSSL support, signaling the need for compatibility tests across build configurations.
- The version and OpenSSL mask helpers imply build-time feature matrices rather than one fixed runtime contract.
