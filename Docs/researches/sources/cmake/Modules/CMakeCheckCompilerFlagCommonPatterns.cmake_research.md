# Research: sources/cmake/Modules/CMakeCheckCompilerFlagCommonPatterns.cmake

## Purpose
This module is an internal helper library for compiler-flag probe modules. It centralizes the regex patterns that indicate a compiler did not actually accept a flag, even if the compile step itself may still have exited successfully.

## Important APIs/Data Structures
- Macro `CHECK_COMPILER_FLAG_COMMON_PATTERNS(_VAR)` sets a list value containing many `FAIL_REGEX` entries.
- Patterns cover GNU, Clang, MSVC, Intel, XL, PGI, SunPro, TI, and others.

## Control Flow
- Single macro assignment only.
- No branching or side effects beyond setting the target variable.

## Dependencies
- No includes.
- Meant to be included by `Check*CompilerFlag.cmake` modules.

## Integration Points
- Consumers append or pass the generated regex list into `try_compile`-based flag checks so warnings like “unknown option” become probe failures.

## Risks
- Pattern quality determines false positives and false negatives across many toolchains.
- The file explicitly warns that it is internal and may change incompatibly between releases.

## Test/Build Signals
- No standalone tests.
- Validation is indirect: downstream flag-check modules should reject unsupported flags on compilers that only warn.
