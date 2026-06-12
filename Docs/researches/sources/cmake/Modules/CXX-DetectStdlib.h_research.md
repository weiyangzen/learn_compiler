# Research: sources/cmake/Modules/CXX-DetectStdlib.h

## Purpose
Provides a tiny compile-time probe payload that identifies which C++ standard library macros are visible when the compiler includes `<version>`.

## Important APIs/Data Structures
Important probe tokens are `_LIBCPP_VERSION`, `__GLIBCXX__`, and the emitted markers `CMAKE-STDLIB-DETECT: libc++`, `CMAKE-STDLIB-DETECT: libstdc++`, or `CMAKE-STDLIB-DETECT: UNKNOWN`.

## Control Flow
The header includes `<version>`, checks known vendor macros in priority order, and leaves a recognizable string in the preprocessed/compiled output that higher-level CMake logic can scrape.

## Dependencies
It depends on the standard library implementation exposing `<version>` and one of the expected implementation macros. It has no standalone runtime behavior.

## Integration Points
This file is used as a probe payload by a surrounding Clang/C++ standard-library detection flow rather than being built as part of the main project.

## Risks
The probe is intentionally narrow: uncommon standard libraries or changes in vendor macros collapse to `UNKNOWN`, which can block later logic such as `import std` metadata discovery.

## Test/Build Signals
The main signal is whether the expected marker string appears during the detection compile or preprocess step.
