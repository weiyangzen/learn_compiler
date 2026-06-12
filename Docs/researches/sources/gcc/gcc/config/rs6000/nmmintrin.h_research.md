# Research: sources/gcc/gcc/config/rs6000/nmmintrin.h

## Purpose
This is a thin compatibility header for Intel SSE4.2 naming on PowerPC. In this rs6000 port it serves primarily as an include alias rather than a standalone implementation unit.

## Important APIs/data structures
- Include guard `_NMMINTRIN_H_INCLUDED`.
- Optional warning block about x86 intrinsic porting semantics unless `NO_WARN_X86_INTRINSICS` is defined.
- Single functional dependency: `#include <smmintrin.h>`.

## Control flow
There is no operational control flow beyond the include guard. Any functionality comes from the included SSE4.1 compatibility header.

## Dependencies
- Depends entirely on `smmintrin.h` for the actual intrinsic declarations and definitions.
- Shares the x86-intrinsics portability warning convention used by neighboring rs6000 compatibility headers.

## Integration points
- Lets code that expects `<nmmintrin.h>` compile on rs6000 without duplicating SSE4.2 declarations here.
- Part of the broader PowerPC compatibility stack for x86 SIMD source migration.

## Risks
- Because it only includes `smmintrin.h`, any SSE4.2-specific behavior not covered there would be absent.
- The warning block is comment-only here, unlike some other headers that use `#error`; callers may not notice portability caveats.

## Test/build signals
- The main signal is successful inclusion through translation units that normally include `<nmmintrin.h>`.
- Downstream tests belong to `smmintrin.h` and the rest of the SSE compatibility surface rather than this file itself.
