# Research: sources/gcc/gcc/config/i386/ammintrin.h

## Purpose
This header implements GCC intrinsics for AMD SSE4A functionality. It wraps streaming scalar stores and extraction/insertion helpers around GCC x86 builtins while automatically enabling `sse4a` when the translation unit was not already compiled for it.

## Important APIs/data structures
The public APIs include `_mm_stream_sd`, `_mm_stream_ss`, `_mm_extract_si64`, `_mm_extracti_si64`, `_mm_insert_si64`, and `_mm_inserti_si64`. The file uses `#pragma GCC target("sse4a")` under a push/pop options pair and includes `<pmmintrin.h>` for prerequisite SIMD types.

## Control flow
The header first ensures prerequisite SSE headers are available, then conditionally pushes `sse4a` target options if `__SSE4A__` is absent. Optimized builds use inline functions for the immediate forms, while non-optimized builds use macros so immediates can still reach the builtin interface correctly.

## Dependencies
Dependencies include SSE type definitions from `<pmmintrin.h>`, GCC x86 builtins such as `__builtin_ia32_extrqi`, and pragma-based per-header target enabling support.

## Integration points
This header integrates with the x86 intrinsic umbrella system and with the GCC builtin lowering path for SSE4A instructions. The push/pop target pragmas make it usable from code that was not globally compiled with `-msse4a`.

## Risks
Immediate-operand intrinsics are sensitive to constant-expression handling, which is why optimized and non-optimized paths differ. Any mistake in pragma pairing or builtin typing would either leak target options outside the header or emit illegal instructions.

## Test/build signals
Signals include successful inclusion through the intrinsic umbrella stack and correct compilation in both optimized and non-optimized modes. Good tests verify pragma scoping, immediate handling, and generated SSE4A instruction selection.
