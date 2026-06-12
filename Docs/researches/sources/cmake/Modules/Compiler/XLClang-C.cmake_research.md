# Research: sources/cmake/Modules/Compiler/XLClang-C.cmake

## Purpose
This module configures CMake's C-language behavior for IBM's clang-based XL compiler. It applies XLClang common defaults, forces explicit C language mode, and maps C standard requests to version-dependent compiler flags.

## Important APIs/Data Structures
The file calls `__compiler_xlclang(C)` from `Compiler/XLClang.cmake`, sets `CMAKE_C_COMPILE_OPTIONS_EXPLICIT_LANGUAGE`, and populates standard-selection variables such as `CMAKE_C90_STANDARD_COMPILE_OPTION`, `CMAKE_C99_STANDARD_COMPILE_OPTION`, `CMAKE_C11_STANDARD_COMPILE_OPTION`, corresponding extension options, support markers, and `CMAKE_C_STANDARD_LATEST`.

## Control Flow
After importing common XLClang support, the module enforces `-x c`. A version gate at `13.1.1+` enables C90 and C99 mappings and initially assigns C11 to `-qlanglvl=extc1x`. A nested `13.1.2+` gate switches C11 to standard clang-style `-std=c11` and marks it fully supported. The file ends by asking `__compiler_check_default_language_standard(C 13.1.1 99)` to infer the compiler's baseline default standard.

## Dependencies
Its direct dependency is `Compiler/XLClang.cmake`, which itself builds on `Compiler/XL.cmake`. It also depends on CMake's default-language-standard helper.

## Integration Points
This module is selected after compiler identification for XLClang C. The variables it sets feed compile-feature resolution, generated compile rules, and standard flag emission for C targets.

## Risks
There is a behavior change between 13.1.1 and 13.1.2 for C11 flag spelling, so projects relying on exact flags may see generator differences across patch releases. The module advertises support via coarse version gates rather than per-feature checks, which can hide edge incompatibilities.

## Test/Build Signals
Generated C compilation should include `-x c` and, when standards are requested, `-std=c89`, `-std=c99`, `-std=c11`, or the earlier `-qlanglvl=extc1x` depending on compiler version. Default-standard inference should treat XLClang 13.1.1+ as defaulting to C99.
