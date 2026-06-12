# Research: sources/gcc/config/sjlj.m4

## Purpose
`sjlj.m4` determines whether the compiler is configured to use setjmp/longjmp exceptions instead of DWARF or other unwinding models.

## Important APIs/Data Structures
The macro `GCC_CHECK_SJLJ_EXCEPTIONS` caches `ac_cv_sjlj_exceptions` using `AC_COMPILE_IFELSE` and the predefined macro `__USING_SJLJ_EXCEPTIONS__`.

## Control Flow
The probe compiles a translation unit that intentionally fails if `__USING_SJLJ_EXCEPTIONS__` is defined. A successful compile means SJLJ is not in use; a failure means the compiler is configured for SJLJ exceptions.

## Dependencies
This test depends on the compiler exposing the exception model through the predefined macro and on the current language mode preserving that behavior.

## Integration Points
Runtime libraries or tests that need to know the compiler’s exception model can branch on the cached configure result rather than duplicating compiler predefine checks.

## Risks
The macro detects compiler configuration, not necessarily the final runtime behavior of every object in a mixed toolchain. It is also only as accurate as the predefined macro contract.

## Test/Build Signals
The configure line `checking whether the compiler is configured for setjmp/longjmp exceptions` is the main signal. The cached yes/no result is then available to subsequent configure logic.
