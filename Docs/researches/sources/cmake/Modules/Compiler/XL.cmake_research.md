# Research: sources/cmake/Modules/Compiler/XL.cmake

## Purpose
This file is the shared foundation for IBM XL language modules. It centralizes generic flag conventions and command templates that are reused by C, C++, and Fortran compiler-specific adapters.

## Important APIs/Data Structures
The include guard is implemented with `__COMPILER_XL`. The main API is `macro(__compiler_xl lang)`, which populates language-keyed variables such as `CMAKE_<lang>_VERBOSE_FLAG`, PIC/PIE flags, warning-as-error handling, response-file syntax, linker-wrapper syntax, default optimization/debug initializers, preprocessing/assembly generation templates, and depfile flags.

## Control Flow
The top level only enforces the single-include guard and imports `Compiler/CMakeCommonCompilerMacros`. All substantive work happens when `__compiler_xl(lang)` is called by language-specific modules. That macro writes a predictable batch of `CMAKE_<lang>_*` variables and appends default build-type flags in place.

## Dependencies
Its only direct dependency is `Compiler/CMakeCommonCompilerMacros`. Consumers depend on this module indirectly through `XL-CXX.cmake`, `XL-Fortran.cmake`, and `XLClang.cmake`.

## Integration Points
This macro forms the base contract for every XL-derived compiler module in the subset. Downstream modules extend or override its defaults, but generated build rules, response-file behavior, depfile emission, and linker-wrapping all originate here.

## Risks
Because this module writes broad defaults for any `lang` value, incorrect callers can poison arbitrary `CMAKE_<lang>_*` variables. The shared settings also assume classic XL semantics, so wrapper modules such as `XLClang.cmake` must override any incompatible flags like PIC or response-file syntax.

## Test/Build Signals
Any build using an XL-based module should inherit markers defined here: `-V` for verbose mode, `-qpic` or an override, `-qoptfile=` response files unless overridden, `-Wl,` linker wrapping, and depfile generation through `-MF <DEP_FILE> -qmakedep=gcc`.
