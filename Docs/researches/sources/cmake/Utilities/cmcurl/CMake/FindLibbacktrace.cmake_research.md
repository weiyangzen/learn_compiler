# Research: sources/cmake/Utilities/cmcurl/CMake/FindLibbacktrace.cmake

## Purpose
This simple find-module locates libbacktrace and exposes it as `CURL::libbacktrace` for optional cmcurl features that need backtrace support.

## Important APIs/Data Structures
Inputs are `LIBBACKTRACE_INCLUDE_DIR` and `LIBBACKTRACE_LIBRARY`. Outputs are `LIBBACKTRACE_FOUND`, `_libbacktrace_INCLUDE_DIRS`, `_libbacktrace_LIBRARIES`, and the imported target `CURL::libbacktrace`.

## Control Flow
The script runs `find_path` for `backtrace.h` and `find_library` for `backtrace` or `libbacktrace`, validates the pair with `find_package_handle_standard_args`, then builds an interface imported target that forwards include and link settings.

## Dependencies
It depends on `FindPackageHandleStandardArgs` and a host installation of libbacktrace headers/libraries. There is no pkg-config or version extraction path in this module.

## Integration Points
Any cmcurl target that needs backtrace support can link `CURL::libbacktrace` instead of handling raw paths. The module participates in the same imported-target pattern used across the dependency find scripts.

## Risks
Because no version information is gathered, downstream code cannot distinguish between older and newer libbacktrace variants through this module alone. The script also references `_libbacktrace_pc_requires` and related interface properties without locally populating them, so those properties are effectively empty unless set elsewhere.

## Test/Build Signals
The configure result is binary: either `LIBBACKTRACE_FOUND` is true and the target exists, or standard-args validation fails. There are no runtime tests in this subset.
