# Research: sources/cmake/Modules/FindQuickTime.cmake

## Purpose
`FindQuickTime.cmake` is a minimal finder for Apple’s deprecated QuickTime framework or library. It exists mainly to expose include and link paths to older projects that still reference QuickTime directly.

## Important APIs/data structures
- `QUICKTIME_INCLUDE_DIR` and `QUICKTIME_LIBRARY` are the only real discovery outputs.
- `QuickTime_FOUND` is derived through `find_package_handle_standard_args`.
- `QUICKTIME_DIR` is the main user-provided hint and is consumed as an environment variable.

## Control flow
The module runs a simple `find_path` for headers (`QuickTime/QuickTime.h` or `QuickTime.h`) and `find_library` for `QuickTime`, both using `ENV QUICKTIME_DIR` plus `include` or `lib` suffixes. It then delegates success/failure reporting to `find_package_handle_standard_args`.

## Dependencies
- Depends only on `find_path`, `find_library`, and `FindPackageHandleStandardArgs`.
- Has no imported target creation and no platform branching beyond standard CMake search behavior.

## Integration points
- Intended for old projects that manually create an imported interface target or directly use `QUICKTIME_INCLUDE_DIR` and `QUICKTIME_LIBRARY`.
- The module documentation explicitly suggests wrapping results in a user-defined `QuickTime::QuickTime` interface target.

## Risks
- QuickTime is deprecated and unsupported, so the module is inherently for legacy compatibility.
- Discovery is shallow; it does not validate headers against the library or inspect versions.
- The environment-hint model assumes a conventional install prefix, which may not match ad hoc SDK layouts.

## Test/build signals
- Successful location of both header and library is the only real signal.
- `find_package_handle_standard_args(QuickTime DEFAULT_MSG QUICKTIME_LIBRARY QUICKTIME_INCLUDE_DIR)` is the final gate.
- There are no compile probes or executable-based validation steps.
