# Research: sources/gcc/gcc/config/i386/immintrin.h

## Purpose
This is the umbrella include for GCC’s x86 intrinsic ecosystem. It pulls together scalar, MMX, SSE, AVX, AVX-512, AMX, and newer extension headers so user code can include one top-level file instead of tracking each ISA-specific header manually.

## Important APIs/Data Structures
The important interface here is the include graph itself. It imports `x86gprintrin.h`, core vector headers such as `mmintrin.h`, `xmmintrin.h`, `emmintrin.h`, `pmmintrin.h`, transaction and crypto headers like `rtmintrin.h`, `keylockerintrin.h`, and newer vector families including AVX10.2 and MOVRS-related headers.

## Control Flow
There is no runtime logic. Compile-time control flow comes from the include order: base scalar/vector types are established first, then progressively newer ISA layers add more types and inline wrappers.

## Dependencies
The file depends entirely on the correctness of the included intrinsic headers and on GCC front-end support for builtin vector types and target-specific builtins. Because it includes a very large set of subheaders, indirect dependencies are extensive.

## Integration Points
User code typically includes `immintrin.h` as the canonical x86 intrinsic entry point. New ISA headers such as `movrsintrin.h` and `keylockerintrin.h` join the public surface by being added to this umbrella.

## Risks
Changing include order can break type availability or expose subheaders before their prerequisites. Because this header centralizes the public intrinsic surface, omissions or duplicate ordering mistakes have a broad user-facing impact.

## Test/Build Signals
Useful signals are preprocessing and compile tests that include only `immintrin.h` and then use representative intrinsics from older and newer ISA families. Breakage often appears as missing type definitions, duplicate declarations, or missing feature wrappers.
