# Research: sources/cmake/Modules/CheckIncludeFiles.cmake

## Purpose
Checks whether multiple headers can be included together in one translation unit, which is useful for detecting header interdependencies that single-header probes would miss.

## Important APIs/Data Structures
Public API: `macro(CHECK_INCLUDE_FILES INCLUDE VARIABLE)`. Important data include the dynamically built `_src_content`, language selection via the optional `LANGUAGE` argument, generated source filename based on `string(MAKE_C_IDENTIFIER)`, and policy-aware link-library handling under `CMP0075`.

## Control Flow
The macro selects C or CXX, constructs a source file containing one `#include` per requested header plus a trivial `main`, summarizes the description for logging, derives optional link options/libraries/directories from `CMAKE_REQUIRED_*`, and runs `try_compile()`. It caches success or failure and emits explicit fatal errors for unsupported argument shapes or languages.

## Dependencies
It depends on either the C or CXX compiler being enabled and on caller-provided `CMAKE_REQUIRED_*` state. The implementation also consults policy `CMP0075` to decide whether required libraries should affect the probe.

## Integration Points
This module is used for platform header-stack checks, such as headers that are only valid when included after another networking or system header.

## Risks
Its behavior is sensitive to argument parsing and policy state. Because it compiles the headers together, a failure can come from ordering conflicts or transitive requirements rather than from any one header being absent.

## Test/Build Signals
The `try_compile()` result cached in the requested variable is the primary signal, and the synthesized human-readable header description shows up in `CHECK_START` logging.
