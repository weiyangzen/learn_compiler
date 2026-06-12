# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_blake2_impl.h

## Purpose
`archive_blake2_impl.h` provides low-level, inline primitives shared by the reference BLAKE2 implementations: endian-aware loads/stores, bit rotations, and secure memory zeroing.

## Important APIs/Data Structures
- Inline load/store helpers: `load16()`, `load32()`, `load64()`, `load48()`, `store16()`, `store32()`, `store64()`, `store48()`.
- Bit operations: `rotr32()`, `rotr64()`.
- Wiping helper: `secure_zero_memory()`.
- Build helper macro: `BLAKE2_INLINE`.

## Control Flow
There is no top-level algorithm here. Callers use these helpers inside compression, initialization, parameter decoding, and finalization paths. Endian branches select either `memcpy`-based native-little-endian access or explicit byte assembly/disassembly.

## Dependencies
- Includes `stdint.h` and `string.h`.
- Depends on a `NATIVE_LITTLE_ENDIAN` build define to choose the fast path.
- `secure_zero_memory()` relies on `__LA_LIBC_CC` from libarchive platform headers being available in translation units that include this header.

## Integration Points
- `archive_blake2s_ref.c` and `archive_blake2sp_ref.c` directly consume these helpers for parameter handling, compression input loading, and key erasure.
- The secure wipe helper is the common place where temporary key blocks are cleared after use.

## Risks
- Endianness handling is correctness-critical; any mismatch in `NATIVE_LITTLE_ENDIAN` would change digest outputs.
- `secure_zero_memory()` uses a volatile function pointer to defeat optimizer removal; if the calling environment changes the `__LA_LIBC_CC` definition incorrectly, builds may fail.

## Test/Build Signals
- The helpers are `static inline`, so build issues show up quickly as compile/link failures in the reference BLAKE2 sources.
- Security-sensitive zeroization is explicitly implemented rather than relying on plain `memset`, signaling awareness of optimizer-elision risks.
