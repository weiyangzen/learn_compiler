# Research: sources/cmake/Modules/Compiler/XL-Fortran.cmake

## Purpose
This module adapts the IBM XL Fortran toolchain to CMake's Fortran model. It defines module/submodule naming conventions, source-format flags, preprocessing behavior, and default compiler options needed for Fortran builds under XL.

## Important APIs/Data Structures
The file imports `Compiler/XL` and invokes `__compiler_xl(Fortran)` to seed generic XL settings. It then sets a number of CMake Fortran variables: `CMAKE_Fortran_SUBMODULE_SEP`, `CMAKE_Fortran_SUBMODULE_EXT`, fixed/free-format flags, module output/include flags, the macro-definition flag, and the preprocessing command template in `CMAKE_Fortran_PREPROCESS_SOURCE`.

## Control Flow
The module executes in a straight line. After generic XL setup, it defines Fortran-specific naming and flag variables, appends `-qthreaded -qhalt=e` to initial flags, disables the normal "create preprocessed source" and "create assembly source" helpers due to XL behavior, and provides a custom preprocessing command that routes through the companion `XL-Fortran/cpp` wrapper. A final version check for compiler versions `>= 15.1.6` enables explicit preprocess on/off compile options.

## Dependencies
Direct dependencies are `Compiler/XL.cmake` and the sibling executable script at `Compiler/XL-Fortran/cpp`. The preprocessing rule also depends on a configured `CMAKE_Fortran_XL_CPP` path and on the shell environment being able to execute the wrapper via `bash`.

## Integration Points
The values here are consumed by CMake's Fortran compilation, module scanning, and preprocessing workflows whenever XL Fortran is the active compiler. The wrapper-based preprocessing path is especially important for IDE generators and build tools that ask CMake to materialize preprocessed outputs.

## Risks
Preprocessing is custom because the compiler's normal `-E` path is unsuitable, so failures in the wrapper script or an unset `CMAKE_Fortran_XL_CPP` can break generated rules. The module assumes specific XL warning IDs and options such as `-qsuppress=1517-020`, which could drift across compiler revisions. It also disables some generic helper paths entirely, so consumers must rely on the provided bespoke command.

## Test/Build Signals
Build output should show `-qthreaded -qhalt=e` on Fortran commands, `-qmoddir=` for module output, and preprocessing commands that pass through `-B "<...>/XL-Fortran/"` with `-WF,--cpp,...,--out,<PREPROCESSED_SOURCE>`. Compiler versions `15.1.6+` should additionally expose `-qpreprocess` and `-qnopreprocess` toggles.
