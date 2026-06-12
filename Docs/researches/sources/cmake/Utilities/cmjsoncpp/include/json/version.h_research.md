# Research: sources/cmake/Utilities/cmjsoncpp/include/json/version.h

## Purpose
`version.h` defines the vendored JsonCpp version macros and the compile-time switch that controls whether secure-memory support is active.

## Important APIs/Data Structures
- Version macros:
  - `JSONCPP_VERSION_STRING "1.9.6"`
  - `JSONCPP_VERSION_MAJOR 1`
  - `JSONCPP_VERSION_MINOR 9`
  - `JSONCPP_VERSION_PATCH 6`
  - `JSONCPP_VERSION_QUALIFIER`
  - `JSONCPP_VERSION_HEXA`
- Secure-memory macro:
  - `JSONCPP_USING_SECURE_MEMORY` defaults to `0` unless `JSONCPP_USE_SECURE_MEMORY` is defined externally.

## Control Flow
- There is no runtime logic.
- At compile time, the file sets the version identity and determines whether code using `Json::Allocator` should choose the secure allocator path.
- The comments document a manual release process that requires synchronized version updates across Meson, CMake, and this header.

## Dependencies
- This header is included by `config.h`.
- The secure-memory macro influences allocator selection in `config.h` and string behavior throughout the library.

## Integration Points
- Consumer code can use the version macros for compile-time checks or diagnostics.
- Build scripts and package metadata should remain consistent with the version recorded here.
- Secure-memory mode links this file conceptually to `allocator.h`.

## Risks
- The comment explicitly notes version data must be updated in three places plus SOVERSION, so release maintenance drift is a known risk.
- Because secure-memory defaults to off unless a separate macro is provided, downstream expectations about zeroing behavior can be wrong if the build flag is omitted.

## Test/Build Signals
- This file is a build/release metadata source more than a runtime component.
- Version consistency checks and secure-memory configuration tests are the main relevant verification points.
