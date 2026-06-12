# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_endian.h

## Purpose
This internal header provides portable little-endian and big-endian encode/decode helpers for libarchive code that reads or writes binary bytestreams independent of host alignment and native endianness.

## Important APIs/Data Structures
There are no structs here; the file exports a family of `static inline` helpers: `archive_be16dec`, `archive_be32dec`, `archive_be64dec`, `archive_le16dec`, `archive_le32dec`, `archive_le64dec`, and the corresponding `*enc` functions. It also conditionally normalizes the `inline` keyword for older compilers.

## Control Flow
Each decoder casts the input buffer to `unsigned char *`, loads bytes into unsigned temporaries, and combines them with shifts. The use of unsigned intermediates is deliberate to avoid undefined behavior from shifting promoted signed values into the sign bit. The 64-bit variants compose two 32-bit operations. The encoders perform the reverse operation by writing masked and shifted byte fragments back into the target buffer.

## Dependencies
This header is intentionally internal and guarded by `__LIBARCHIVE_BUILD`. It depends only on fixed-width integer types already being available in the including translation unit.

## Integration Points
These helpers are low-level building blocks for format readers/writers elsewhere in libarchive that need deterministic byte-order conversion without relying on platform-specific `<endian.h>` APIs or risking unaligned loads.

## Risks
Because the functions are header-inline, mistakes would replicate into every including object file. The compatibility logic that redefines `inline` for older compilers is necessary but can interact badly with nonstandard toolchains. The helpers assume the caller provides buffers of sufficient length; there is no bounds checking.

## Test/Build Signals
The main build signal is successful compilation across the listed legacy compiler families. Runtime confidence comes from binary-format round-trip tests that verify exact 16/32/64-bit encodings on both little-endian and big-endian hosts or emulators.
