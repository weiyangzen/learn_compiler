# Research: sources/cmake/Modules/CMakeDetermineSwiftCompiler.cmake

## Purpose
This module enables Swift by locating `swiftc`, identifying the compiler, determining whether the old or new driver is in use, querying target metadata, resolving auxiliary tools, and writing the `CMakeSwiftCompiler.cmake` snapshot. It combines compiler selection with Swift-specific driver-behavior probing.

## Important APIs/data structures
Important variables include `CMAKE_Swift_COMPILER`, `CMAKE_Swift_COMPILER_ARG1`, `CMAKE_Swift_COMPILER_ID`, `CMAKE_Swift_COMPILER_USE_OLD_DRIVER`, `CMAKE_Swift_MODULE_TRIPLE`, the dry-run directory `CMAKE_Swift_COMPILER_DRIVER_TEST_DIR`, and the final `CMAKE_Swift_COMPILER_ENV_VAR` value `SWIFTC`.

## Control flow
The file loads platform preferences, supports only Xcode and Ninja generators, and selects the compiler via `xcrun --find swiftc`, an explicit `SWIFTC` path, or a candidate list. It performs compiler-id detection through `CMakeDetermineCompilerId.cmake`, then decides old-vs-new driver behavior either from Xcode version or by running a `-wmo -###` dry run in a temporary directory and checking whether a non-Swift input is treated as a linker resource. For Swift 5.2 and newer it also runs `-print-target-info`, extracts `target.moduleTriple` via `string(JSON ...)`, resolves binutils with `CMakeFindBinUtils`, and writes the configured compiler snapshot.

## Dependencies
Dependencies include `CMakeDetermineCompiler.cmake`, `CMakeDetermineCompilerId.cmake`, `CMakeFindBinUtils`, optional platform modules under `Platform/`, and external tools such as `swiftc`, `xcrun`, and Xcode itself for Xcode generators.

## Integration points
Its outputs feed into later Swift rule generation, module-triple-sensitive logic, and reconfigure or `try_compile` flows that reuse `CMakeSwiftCompiler.cmake`. The old-driver flag is especially important for later command-line construction because resource handling differs between driver generations.

## Risks
The driver-detection logic depends on output conventions of a specific dry-run command and on the interpretation of a fake linker resource file, so compiler-driver changes could silently flip the result. The file also only partially validates `-print-target-info` JSON, so malformed or changed schema output would leave `CMAKE_Swift_MODULE_TRIPLE` unset without a dedicated fatal diagnostic.

## Test/build signals
Successful configuration sets `CMAKE_Swift_COMPILER_ID`, `CMAKE_Swift_COMPILER_USE_OLD_DRIVER`, often `CMAKE_Swift_MODULE_TRIPLE`, and writes `CMakeSwiftCompiler.cmake`. Common failures are generator fatal errors, missing `SWIFTC` paths, or configure-log traces showing driver-probe commands whose output did not match expected patterns.
