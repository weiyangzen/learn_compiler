# Research: sources/cmake/Modules/CMakeASM_MARMASMInformation.cmake

## Purpose
This module specializes ASM language support for the Microsoft ARM assembler family (`armasm`/`armasm64`). It sets source extensions, compile/archive rules, and enough MSVC abstraction-table values for CMake's generator expressions and flag logic to treat the assembler like an MSVC-flavored tool.

## Important APIs/Data Structures
- Sets `ASM_DIALECT` to `_MARMASM`.
- Defines `CMAKE_ASM_MARMASM_SOURCE_FILE_EXTENSIONS`, compile rule, and static library rule.
- Populates MSVC-related per-language variables such as runtime-check, runtime-library, and debug-information option tables, mostly with empty strings and `-g` for embedded debug info.
- Includes `CMakeASMInformation`.

## Control Flow
- Linear initialization only: set dialect-specific defaults and delegate to the generic ASM initializer.

## Dependencies
- Depends on `CMakeASMInformation.cmake`.
- Assumes the compiler id will be `MSVC`, matching comments in the file.

## Integration Points
- Consumed after `CMakeDetermineASM_MARMASMCompiler.cmake` selects `armasm` or `armasm64`.
- The MSVC abstraction variables let higher-level target property machinery avoid applying unsupported runtime flags to ARM assembler invocations.

## Risks
- Empty MSVC option mappings mean feature requests silently collapse to no-ops for this language.
- The compile rule shape is specific to the Microsoft ARM assembler CLI and would fail if tool naming or flags drift.

## Test/Build Signals
- No explicit checks.
- Build signal is successful object and archive rule emission for ARM MASM targets under Visual Studio-oriented toolchains.
