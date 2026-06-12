# Research: sources/cmake/Modules/CMakeJOMFindMake.cmake

## Purpose
This helper sets `jom` as the build driver for generators that expect Qt's parallel NMake-compatible tool. It is a one-variable build-program selector.

## Important APIs/data structures
The only significant variable is `CMAKE_MAKE_PROGRAM`, which is written directly to the cache as `jom` and marked advanced.

## Control flow
The module performs a direct cache assignment and then hides the result with `mark_as_advanced`. No discovery or validation is attempted.

## Dependencies
It depends on the external `jom` executable being available when the build is invoked. There are no local helper or template dependencies.

## Integration points
Generators that target JOM include this file so later build invocation logic uses `jom` instead of plain `nmake`. Once cached, the value is reused across configure and build steps.

## Risks
Because the module does not verify the executable exists, configuration can succeed even when `jom` is unavailable. Any incompatibility is postponed until an actual build command is run.

## Test/build signals
The configure-time signal is just a cached `CMAKE_MAKE_PROGRAM` set to `jom`. Real errors show up later as failed build invocation if `jom` cannot be found or executed.
