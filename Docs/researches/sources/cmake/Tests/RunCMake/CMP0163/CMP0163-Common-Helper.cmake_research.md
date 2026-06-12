# Research: sources/cmake/Tests/RunCMake/CMP0163/CMP0163-Common-Helper.cmake

## Purpose
This helper file centralizes repeated `GENERATED` property probes for the CMP0163 suite. Shared test bodies call its macro to print the same property through several path forms and lookup APIs.

## Important APIs/Data Structures
Key commands: `macro`, `get_property`, `message`, `get_source_file_property`, `endmacro`. Important variables/properties: `CMAKE_CURRENT_BINARY_DIR`, `GENERATED`, `CMAKE_CURRENT_SOURCE_DIR`. Defined helpers: `get_and_print_GENERATED_property`.

## Control Flow
The file defines helper routines before invoking them, so evaluation is split between declaration time and later top-level calls.

## Dependencies
This file depends on the surrounding RunCMake directory setup and default CMake built-in commands.

## Integration Points
The file integrates with sibling fixtures and the directory `RunCMakeTest.cmake` driver rather than with production build logic.

## Risks
The test is tightly coupled to the current semantics of the named policy, so upstream policy churn can invalidate the report quickly.

## Test/Build Signals
The file emits direct configure-time signals through CMake messages or property/diagnostic checks, so success depends on those checks remaining aligned with the current CMake implementation.
