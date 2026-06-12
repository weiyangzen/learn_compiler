# Research: sources/gcc/gcc/testsuite/gcc.target/i386/sse-18.c

## Purpose
This runtime SSE2 test checks that `_mm_set1_epi8` replicates a byte identically to the explicit 16-argument `_mm_set_epi8` form across the full signed `char` range.

## Important APIs/Data Structures
The main APIs are `_mm_set1_epi8` and `_mm_set_epi8`. Local union `u` overlays `__m128i` with `char[16]` for byte-wise comparison.

## Control Flow
`sse2_test` iterates `i` from `-128` to `127`, builds one vector with `foo((char)i)` using the splat intrinsic and another with `bar((char)i)` using sixteen explicit arguments, then compares all 16 bytes and aborts on any mismatch.

## Dependencies
It depends on `sse2-check.h`, `<emmintrin.h>`, and runtime SSE2 support.

## Integration Points
This provides exhaustive semantic validation for one specific intrinsic lowering, complementing the compile-only assembly test in `sse-19.c`.

## Risks
The exhaustive loop is small enough to be practical but still only checks one intrinsic family. Any issue in `char` signedness handling would show up quickly here.

## Test/Build Signals
Success is host-gated runtime completion with no abort for all 256 byte values.
