# Research: sources/gcc/gcc/config/s390/s390intrin.h

## Purpose
This header is the user-facing umbrella include for S/390 intrinsics. It validates that compilation is happening for an S/390 target and conditionally exposes transactional-memory and vector intrinsic headers based on feature macros.

## Important APIs/Data Structures
- Platform guard: `#ifndef __s390__` emits a hard error when the header is included on the wrong target/compiler.
- Feature-gated includes: `__HTM__` enables `<htmintrin.h>` and `__VEC__` enables `<vecintrin.h>`.
- No runtime functions or structs are defined here; its API surface is inclusion policy.

## Control Flow
- The file is entirely preprocessor-driven.
- Inclusion succeeds only on S/390.
- Additional intrinsic families are layered in only when the compiler has already exposed the corresponding feature macros.

## Dependencies
- Depends on predefined target macro `__s390__`.
- Depends on companion headers `htmintrin.h` and `vecintrin.h` being reachable in the configured include path.
- Assumes backend option handling has defined `__HTM__` and `__VEC__` accurately.

## Integration Points
- Used by C/C++ user code as the single entry point for S/390 intrinsic access.
- Bridges frontend-visible predefined macros with backend builtin implementations declared in the specialized intrinsic headers.

## Risks
- If predefined feature macros drift from actual code-generation support, this header can expose APIs that later fail to compile or assemble.
- Because it is only a wrapper, missing include-path setup for the subordinate headers causes immediate user-facing failures.

## Test/Build Signals
- Build validation is primarily compile-time: include the header on S/390 and non-S/390 targets and confirm the guard behavior.
- Feature-matrix tests should cover plain S/390, HTM-enabled, vector-enabled, and combined HTM+vector compilations.
