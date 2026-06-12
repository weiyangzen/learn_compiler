# Research: sources/gcc/libgcc/config/ia64/crtfastmath.c

## Purpose
Installs a process-wide IA-64 floating-point status register configuration for fast-math style non-IEEE execution without introducing a libm dependency.

## Important APIs/Data Structures
Defines `FE_NONIEEE_ENV` and a constructor function `__ia64_set_fast_math` that writes the value directly into `ar.fpsr` via inline assembly.

## Control Flow
At load time the constructor runs automatically before user code. It performs one side effect: `mov.m ar.fpsr=<constant>`, replacing the default floating-point environment with a non-IEEE configuration selected by startup object choice.

## Dependencies
Depends only on the compiler’s constructor attribute and IA-64 inline assembly support. It intentionally avoids `fesetenv()` to keep libgcc independent of libm.

## Integration Points
Integrated as an optional startup object used when GCC wants to force fast-math semantics early in process initialization.

## Risks
This is a global setting. Any binary linked with this object changes FPSR for all later code, including libraries that expect stricter IEEE semantics.

## Test/Build Signals
Build signals are trivial compilation and constructor retention by the linker. Runtime signals are changes in exception and rounding behavior consistent with the encoded non-IEEE environment.
