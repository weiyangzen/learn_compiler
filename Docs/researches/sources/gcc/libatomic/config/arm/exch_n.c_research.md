# Research: sources/gcc/libatomic/config/arm/exch_n.c

## Purpose
Provides optimized ARM implementations of 1-byte and 2-byte atomic exchange when the hardware has word-sized `ldrex/strex` but lacks native byte/halfword exclusive stores. It avoids the more generic fallback by using SIMD flag-setting tricks to splice subword values into a word atomically.

## Important APIs/Data Structures
- `SIZE(libat_exchange)` is defined for `N == 2` and `N == 1` under the right feature conditions.
- `HAVE_STREX`, `HAVE_STREXBH`, and `__ARM_FEATURE_SIMD32` gate the custom paths.
- Inline assembly uses `ldrex`, `strex`, `sel`, `uadd16`, and `uadd8` plus APSR carry/GE flags.
- The file ends by including `../../exch_n.c` so unsupported widths fall through to the generic implementation.

## Control Flow
For `N == 2`, the function issues seq_cst fences before and after an aligned word CAS loop. It derives halfword position from pointer alignment, shifts the mask and new value conditionally, loads the containing word with `ldrex`, extracts the old halfword, merges the replacement with `sel`, and retries `strex` until the exclusive store succeeds. For `N == 1`, it similarly aligns to the containing word, computes a byte mask and shift, uses `uadd8` to populate APSR.GE, then loops on `ldrex/strex` until the byte replacement commits.

## Dependencies
- `libatomic_i.h` for generic type macros and `WORDSIZE`-based packing helpers.
- `arm-config.h` for feature detection.
- GCC inline assembly support for ARM condition codes and SIMD32 instructions.

## Integration Points
This file is a target override layered ahead of the generic `exch_n.c` backend. It gives ARM targets with partial exclusive-store support better subword exchange performance while preserving the same exported `libat_exchange` interface used by the rest of libatomic.

## Risks
The implementation is tightly coupled to ARM endianness, pointer alignment, and condition-flag semantics; mistakes here would corrupt neighboring bytes or return the wrong old value. The functions always fence as seq_cst and ignore the passed `smodel`, which is conservative but may hide performance opportunities. These paths only compile when SIMD32 is available, so coverage gaps are easy if tests run mostly on newer ARM cores with native `strexb/h`.

## Test/Build Signals
Builds for ARM targets exposing `__ARM_FEATURE_SIMD32` and `HAVE_STREX` but not `HAVE_STREXBH` should compile these overrides before the generic include. Useful validation cases are byte and halfword exchange tests on odd/even subword alignments and big-endian ARM configurations.
