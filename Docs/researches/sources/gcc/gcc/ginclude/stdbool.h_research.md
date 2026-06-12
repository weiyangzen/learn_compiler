# Research: sources/gcc/gcc/ginclude/stdbool.h

## Purpose
This header implements the standard `<stdbool.h>` interface, bridging older C dialects to `_Bool` and exposing the standard truth macros where the language does not already provide them as keywords.

## Important APIs/Data Structures
- In C before C23: `bool`, `true`, and `false` macros.
- In C++: `_Bool` is defined as `bool` as a GCC extension.
- Feature macro `__bool_true_false_are_defined`.

## Control Flow
The logic is entirely preprocessor-based. In pre-C23 C it defines the traditional macros; in C23 it leaves them undefined because they are language keywords. In C++ it provides `_Bool` compatibility instead of the C macro set.

## Dependencies
The header depends only on `__cplusplus` and `__STDC_VERSION__`.

## Integration Points
As part of GCC's installed headers, it mediates source compatibility across old C, new C23, and C++ compilation modes. It is not used by the compiler middle-end directly.

## Risks
Dialect-sensitive behavior is the main risk. Code that assumes `bool` is a macro can break in C23, and code that relies on `_Bool` in C++ is already depending on a GCC extension rather than portable standard behavior.

## Test/Build Signals
Preprocessing and compile tests under C90/C99/C11/C23 and C++ are the relevant signal. The expected behavior is macro visibility, not runtime output.
