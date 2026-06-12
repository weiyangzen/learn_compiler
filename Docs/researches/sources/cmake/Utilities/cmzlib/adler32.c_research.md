# Research: sources/cmake/Utilities/cmzlib/adler32.c

## Purpose
This file implements zlib's Adler-32 checksum routines, including streaming computation and checksum combination for concatenated data ranges.

## Important APIs/Data Structures
- Constants and macros: `BASE`, `NMAX`, `DO1/DO2/DO4/DO8/DO16`, and optional `NO_DIVIDE` reduction helpers.
- `adler32_z(uLong, const Bytef *, z_size_t)`: primary length-safe implementation.
- `adler32(uLong, const Bytef *, uInt)`: compatibility wrapper.
- `adler32_combine()` and `adler32_combine64()`: combine precomputed checksums.
- Internal `adler32_combine_()` helper for shared combination logic.

## Control Flow
`adler32_z()` splits the incoming checksum into its two component sums, handles fast paths for `len == 1`, null-buffer initialization, and short buffers, then processes long buffers in `NMAX`-sized chunks with 16-byte loop unrolling. Modular reduction is deferred strategically to reduce division cost. The final checksum recombines the two sums into the Adler-32 result.

Combination goes through `adler32_combine_()`, which validates `len2`, reduces it modulo `BASE`, and applies the standard Adler concatenation formula to merge the left and right checksums as if their payloads had been concatenated.

## Dependencies
- `zutil.h` for zlib types and macros such as `uLong`, `Bytef`, `z_size_t`, `z_off_t`, and `z_off64_t`.
- Optional `NO_DIVIDE` compile-time mode changes the modular arithmetic implementation.

## Integration Points
- Used by zlib compression and container code wherever Adler-32 is required for integrity checking.
- The wrapper and combine functions preserve the public zlib API surface expected by callers and by the symbol-mangling header in this directory.

## Risks
- Arithmetic depends on careful overflow bounds (`NMAX`) and manual modulo timing; incorrect edits would silently corrupt checksums.
- Negative `len2` in combine returns `0xffffffffUL` as a debugging clue, which callers must not mistake for a valid checksum.
- Performance and code shape vary depending on `NO_DIVIDE`, so platform-specific tuning changes can affect both speed and maintainability.

## Test/Build Signals
- No direct tests live in this file.
- Build signal is that it compiles cleanly as part of `cmzlib`.
- Functional validation should cover null-buffer initialization, short and long inputs, compatibility between `adler32` and `adler32_z`, and correctness of checksum combination versus hashing concatenated buffers directly.
