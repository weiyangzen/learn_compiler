# Research: sources/gcc/gcc/config/rs6000/aix-stdint.h

## Purpose
This header defines the `<stdint.h>` type mapping that GCC should expose when targeting AIX on RS/6000. It adapts exact-width and fast/least-width integer typedefs to AIX's `long` size model.

## Important APIs/Data Structures
- Type macros such as `INT8_TYPE`, `INT16_TYPE`, `INT32_TYPE`, `INT64_TYPE`, and unsigned equivalents drive GCC's stdint header generation.
- `INT_LEAST*` and `INT_FAST*` macros specify the fallback and performance-oriented typedef families.
- `INTPTR_TYPE` and `UINTPTR_TYPE` bind pointer-sized integer typedefs to AIX's pointer model.
- `SIG_ATOMIC_TYPE` fixes the type used for `sig_atomic_t`.

## Control Flow
The only conditional behavior is embedded in macros like `INT64_TYPE` and `UINT64_TYPE`, which select `long` or `long long` depending on `LONG_TYPE_SIZE`. Everything else is declarative and consumed later by GCC's header-generation logic.

## Dependencies
- `LONG_TYPE_SIZE` from the active target configuration.
- GCC's target header-generation machinery that reads these string-valued macros when emitting the target `stdint.h`.

## Integration Points
This file is pulled into AIX RS/6000 target configurations so the generated target headers match the ABI and C library expectations. Its outputs influence user-visible typedefs rather than code generation directly.

## Risks
- If `LONG_TYPE_SIZE` changes or is mis-specified, the 64-bit typedefs can diverge from the ABI.
- Because the file encodes types as strings, mistakes surface late in generated headers and downstream compilation rather than in this file itself.

## Test/Build Signals
Signals include successful generation of target headers, correct `stdint.h` typedefs for 32-bit and 64-bit AIX builds, and ABI-compatible sizes for `intptr_t`, `uint64_t`, and `sig_atomic_t`.
