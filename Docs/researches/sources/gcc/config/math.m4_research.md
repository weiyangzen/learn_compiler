# Research: sources/gcc/config/math.m4

## Purpose
`math.m4` packages repeated configure checks for math libraries, math headers, ordinary math functions, and inline builtin math fallbacks.

## Important APIs/Data Structures
The file defines `GCC_CHECK_LIBM`, `GCC_CHECK_MATH_HEADERS`, `GCC_CHECK_MATH_FUNC`, `GCC_CHECK_MATH_INLINE_BUILTIN_FALLBACK1`, and `GCC_CHECK_MATH_INLINE_BUILTIN_FALLBACK2`. It uses cache variables such as `gcc_cv_math_func_<name>` and `gcc_cv_math_inline_builtin_<name>` and emits function-specific `HAVE_*` defines through `AS_TR_CPP`.

## Control Flow
`GCC_CHECK_LIBM` determines whether `-lm` is required. `GCC_CHECK_MATH_HEADERS` prepares the right include set. `GCC_CHECK_MATH_FUNC` then links a caller-named math function with the discovered header/library context and defines availability on success. The two builtin fallback macros attempt to link inline wrappers around `__builtin_<name>` for one- and two-argument functions, respectively, allowing GCC to use inline builtins when the library symbol itself may be absent or expensive.

## Dependencies
These macros depend on compiler builtins, standard math headers, and the platform’s libm organization. They use `AC_LINK_IFELSE`, so they validate both symbol visibility and linkability.

## Integration Points
GCC runtime libraries and front-end support code can reuse these macros whenever they need consistent detection of libm functions or safe builtin replacements.

## Risks
Math availability can vary with feature macros, optimization settings, and target ABIs, so cache reuse across different flag sets may be misleading. Builtin success also does not guarantee identical numerical semantics to a libm implementation.

## Test/Build Signals
Configure logs show per-function checks such as `checking for sin` or `checking for inline __builtin_sqrt`. Resulting `HAVE_*` defines are the direct build-time signal consumed by source code.
