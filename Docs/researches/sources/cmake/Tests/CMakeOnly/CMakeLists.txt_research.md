# Research: sources/cmake/Tests/CMakeOnly/CMakeLists.txt

## Purpose
This `CMakeLists.txt` is a test-suite entry point that registers one or more CTest cases and shapes how nested test directories are configured. Its job is to translate a directory of fixtures into reproducible configure/build/test invocations.

## Important APIs/Data Structures
Locally defined helpers: `add_CMakeOnly_test`, `add_major_test`. Primary CMake commands exercised: `configure_file`, `macro`, `add_test`, `endmacro`, `add_CMakeOnly_test`, `if`, `set`, `endif`, `set_property`, `include`. Important variables/data holders include `CMake_TEST_CMakeOnly.LinkInterfaceLoop_TIMEOUT`.

## Control Flow
The script is driven by function=1, macro=1, foreach=1, if=3. Control enters the file through CMake configure or CTest registration, then dispatches into named test cases or helper macros based on configured variables.

## Dependencies
Direct dependencies include `CMakeParseArguments`.

## Integration Points
It integrates with CTest by registering configure/build/script invocations that are picked up by the enclosing `Tests` tree. `configure_file()` is used as an integration seam to generate per-test scripts or project-specific CPack configuration from templates.

## Risks
The file is part of a regression-oriented test area, so its main risk is unintended semantic drift relative to the harness that consumes it.

## Test/Build Signals
The file contributes direct CTest registrations.
