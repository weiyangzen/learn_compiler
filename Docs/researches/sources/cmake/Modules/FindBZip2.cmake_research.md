# Research: sources/cmake/Modules/FindBZip2.cmake

## Purpose

`FindBZip2.cmake` locates the BZip2 compression library and headers, extracts the library version from `bzlib.h`, detects whether the installation uses prefixed `BZ2_` symbols, and publishes an imported target that supports debug/release library variants.

## Important APIs/Data Structures

- Header discovery:
  `find_path(BZIP2_INCLUDE_DIR bzlib.h ...)`.
- Library discovery:
  `find_library(BZIP2_LIBRARY_RELEASE ...)` and `find_library(BZIP2_LIBRARY_DEBUG ...)`.
- Multi-config normalization:
  `SelectLibraryConfigurations.cmake` and `select_library_configurations(BZIP2)` combine debug/release results into the canonical library variables.
- Version extraction:
  `file(STRINGS ... bzlib.h ...)` parses the embedded `bzip2/libbzip2 version ...` banner.
- Symbol probe:
  `CheckSymbolExists.cmake` plus `CMakePushCheckState.cmake` check whether `BZ2_bzCompressInit` exists and store the result in `BZIP2_NEED_PREFIX`.
- Result handling:
  `find_package_handle_standard_args(BZip2 REQUIRED_VARS BZIP2_LIBRARIES BZIP2_INCLUDE_DIR VERSION_VAR BZip2_VERSION)`.
- Imported target:
  `BZip2::BZip2` with include directories and configuration-specific imported locations.

## Control Flow

- The module pushes policy scope and enables `CMP0159 NEW` for predictable regex-match behavior from `file(STRINGS)`.
- It seeds a small Windows registry-based search path hint for GnuWin32 installations.
- The include directory is located first.
- If `BZIP2_LIBRARIES` is not already preset, the module searches for release and debug library names, then delegates to `select_library_configurations()` to assemble the canonical library variable.
- If `BZIP2_LIBRARIES` was preset externally, it is normalized with `file(TO_CMAKE_PATH ...)`.
- When `bzlib.h` exists, the module extracts version text and assigns it to `BZIP2_VERSION_STRING`, `BZIP2_VERSION`, and `BZip2_VERSION`.
- `find_package_handle_standard_args()` computes `BZip2_FOUND`.
- On success, the module:
  sets `BZIP2_INCLUDE_DIRS`,
  pushes a temporary check state,
  sets required includes/libraries for probing,
  optionally prepends `stdio.h` to the probe header list for versions older than 1.0.2,
  checks for the prefixed `BZ2_bzCompressInit` symbol,
  and then creates `BZip2::BZip2` with release/debug imported locations when available.
- The include cache variable is marked advanced and the policy scope is closed.

## Dependencies

- Built-in CMake commands:
  `find_path`, `find_library`, `file(STRINGS)`, `file(TO_CMAKE_PATH)`, `add_library`, and target property setters.
- Support modules:
  `SelectLibraryConfigurations.cmake`,
  `FindPackageHandleStandardArgs`,
  `CheckSymbolExists.cmake`,
  and `CMakePushCheckState.cmake`.
- Host/compiler capability:
  symbol probing requires a working compile/link check environment.

## Integration Points

- Downstream projects typically consume `BZip2::BZip2`.
- Raw variables remain available for legacy integration, including `BZIP2_NEED_PREFIX` for source code that must adapt to old BZip2 APIs.
- Multi-config generators benefit from the module’s ability to keep debug and release library locations distinct inside the imported target.

## Risks

- Version extraction depends on a banner line in `bzlib.h`; repackaged or heavily modified headers may defeat it without blocking basic discovery.
- `BZIP2_NEED_PREFIX` detection relies on compile/link probing, so cross-compiling or restricted test environments may complicate this part of discovery.
- External presets of `BZIP2_LIBRARIES` bypass the module’s own release/debug search logic and assume the caller supplied a usable path/list.

## Test/Build Signals

- Positive signal:
  `BZip2_FOUND` true, `BZIP2_INCLUDE_DIRS` set, and `BZip2::BZip2` created.
- Negative signal:
  standard-args failure if headers or libraries are missing.
- Probe signal:
  `BZIP2_NEED_PREFIX` confirms whether the discovered library exposes modern prefixed symbols, which is a direct compile/link compatibility signal rather than just path discovery.
