# Research: sources/gcc/gcc/config/rs6000/immintrin.h

## Purpose
This header is the RS/6000 compatibility umbrella for x86 intrinsic families. It aggregates the Power-provided emulation or compatibility headers corresponding to MMX through SSE4 so code including `immintrin.h` can pick up the expected layered intrinsic API set.

## Important APIs/Data Structures
- Include guard `_IMMINTRIN_H_INCLUDED` prevents repeated expansion.
- The file includes `x86gprintrin.h`, `mmintrin.h`, `xmmintrin.h`, `emmintrin.h`, `pmmintrin.h`, `tmmintrin.h`, and `smmintrin.h` in that order.
- It exports no functions or macros directly beyond what those component headers define.

## Control Flow
There is no local logic. Inclusion simply cascades through the component intrinsic headers, making this file an aggregation point rather than an implementation site.

## Dependencies
- Depends entirely on the presence of the listed intrinsic compatibility headers in the RS/6000 configuration tree or include search path.
- Inherits all target gating, type definitions, and builtin requirements from those included headers, especially the SSE compatibility layers.

## Integration Points
- Serves as the standard top-level include for code expecting Intel-style intrinsic umbrella semantics on Power targets.
- Connects user code to the Power implementations of lower-level x86 intrinsic APIs such as the large `emmintrin.h` compatibility layer.
- Allows GCC's include hierarchy for RS/6000 x86-compat intrinsics to mirror the familiar x86 header stack.

## Risks
- Because it is only an umbrella, correctness depends on the included headers exposing a compatible surface and being ordered so dependent types are available when needed.
- Any missing or inconsistent subheader will surface here as a build failure for users expecting the full intrinsic family through one include.
- Compatibility expectations can be broader than what the Power implementations actually support, especially for code that assumes exact x86 semantics.

## Test/Build Signals
- Inclusion smoke tests are the main signal: code that includes only `immintrin.h` should compile when the underlying compatibility headers are enabled.
- Broader x86-intrinsic compatibility tests indirectly validate this header by confirming the full include stack resolves correctly.
