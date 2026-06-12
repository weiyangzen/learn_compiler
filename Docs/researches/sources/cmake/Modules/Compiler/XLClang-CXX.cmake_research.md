# Research: sources/cmake/Modules/Compiler/XLClang-CXX.cmake

## Purpose
This module configures CMake's C++ support for IBM's clang-based XL compiler. It extends common XLClang defaults with C++ language-mode forcing, version-based standard flag mapping, and a custom object compile rule.

## Important APIs/Data Structures
Key variables set here are `CMAKE_CXX_COMPILE_OPTIONS_EXPLICIT_LANGUAGE`, the `CMAKE_CXX98/11/14_*` standard and extension options, `CMAKE_CXX_STANDARD_LATEST`, and the full compile rule stored in `CMAKE_CXX_COMPILE_OBJECT`.

## Control Flow
The module first imports `Compiler/XLClang` and runs `__compiler_xlclang(CXX)`. It forces `-x c++`, then uses a `13.1.1+` gate to mark C++98 and C++11 support and set initial `-qlanglvl=extended0x` behavior. A `13.1.2+` gate moves C++11 and C++14 to `-std=c++11` and `-std=c++1y`, and a later `16.1.0+` gate updates C++14 spelling to `-std=c++14`. It then checks the default language standard and overrides the compile-object template to include `-x c++`.

## Dependencies
The file depends on `Compiler/XLClang.cmake` and the helper `__compiler_check_default_language_standard`. Through the common layer it also inherits `Compiler/XL.cmake`.

## Integration Points
It is the active compiler module when CMake detects XLClang for C++. Its variables drive compile-feature selection and exact generated compile commands for C++ targets.

## Risks
Standard support is coarse and version-based, so the advertised support matrix may be broader than the compiler's actual feature completeness. The switch from `-qlanglvl` to `-std=` forms across versions can affect reproducibility if projects compare raw flags.

## Test/Build Signals
Expected build signals are `-x c++` on compile lines and version-appropriate standard flags such as `-qlanglvl=extended0x`, `-std=c++11`, `-std=c++1y`, or `-std=c++14`. The compile rule should show the explicit language option before normal flags.
