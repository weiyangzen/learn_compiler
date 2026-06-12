# Research: sources/cmake/Source/cmDebugTools.h

## Purpose
Provides a minimal debug-print macro for ad hoc instrumentation. It is a header-only utility intended for local diagnostics rather than structured logging.

## Important APIs/Data Structures
The user-facing API is `CM_DBG(expr)`, which forwards to the templated `cm::dbg_impl`. `dbg_impl` prints file, line, expression text, and evaluated value to `std::cerr`, then returns the value unchanged.

## Control Flow
At call sites, the macro evaluates the expression once, conditionally emits a line unless `CMAKE_NO_DBG` is set in the environment, and returns the original value so the macro can be embedded in expressions.

## Dependencies
Depends on `cmSystemTools::GetEnvVar` and standard iostreams. The helper is defined in an anonymous namespace inside `namespace cm`, making it header-local per translation unit.

## Integration Points
Useful for temporary debugging across the CMake source tree without introducing persistent logging dependencies. Because it returns the value, it can instrument expressions inline during development.

## Risks
As a macro plus header-local template, it is unsuitable for stable logging or performance-sensitive hot paths. It also requires streamed types to define `operator<<`, otherwise instrumentation attempts will fail to compile.

## Test/Build Signals
There is no dedicated test surface here; success is mostly compile-time. The environment-variable gate is the only runtime behavior worth checking if this helper is relied on in tests.
