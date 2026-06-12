# Research: sources/cmake/Modules/FindLTTngUST.cmake

## Purpose
`FindLTTngUST.cmake` discovers the LTTng user-space tracing library and packages it as a simple imported target plus a few capability/version variables.

## Important APIs/Data Structures
The main outputs are `LTTngUST_FOUND`, `LTTngUST_VERSION`, `LTTNGUST_INCLUDE_DIRS`, `LTTNGUST_LIBRARIES`, `LTTNGUST_HAS_TRACEF`, `LTTNGUST_HAS_TRACELOG`, and the `LTTng::UST` imported target. Deprecated compatibility variables such as `LTTNGUST_FOUND` and `LTTNGUST_VERSION_STRING` are also maintained.

## Control Flow
The module searches for `lttng/tracepoint.h` and the `lttng-ust` library. When both exist, it performs two lightweight feature checks by testing for the presence of `lttng/tracef.h` and `lttng/tracelog.h`. It then parses `lttng/ust-version.h` for major, minor, and patch macros, constructs `LTTngUST_VERSION`, and creates `LTTng::UST` with include directories, the resolved library path, and `CMAKE_DL_LIBS` as an interface dependency. The raw `LTTNGUST_LIBRARIES` variable is also extended with `libdl` before `find_package_handle_standard_args()` validates the result.

## Dependencies
It depends on `FindPackageHandleStandardArgs.cmake` and the platform’s dynamic-loader library via `CMAKE_DL_LIBS`. Feature detection is header-based only; no extra compile checks are performed.

## Integration Points
Projects can link `LTTng::UST` directly or inspect `LTTNGUST_HAS_TRACEF` and `LTTNGUST_HAS_TRACELOG` to conditionally compile trace-site code. The module’s published include and link variables remain available for non-target-based consumers.

## Risks
Optional API detection is based on header presence rather than symbol or compile checks, so headers and libraries could theoretically be out of sync. The documentation block contains a typo in the example package name, which is harmless to execution but worth noting as a maintenance signal. The module assumes `libdl` is required and available whenever LTTng-UST is used.

## Test/Build Signals
The concrete success signals are discovery of both the header tree and the `lttng-ust` library, plus optional feature-header hits and version-macro parsing from `ust-version.h`.
