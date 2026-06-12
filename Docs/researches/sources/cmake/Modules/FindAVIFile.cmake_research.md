# Research: sources/cmake/Modules/FindAVIFile.cmake

## Purpose

`FindAVIFile.cmake` is a small Unix-focused find-module for the legacy AVIFile library. It looks for AVIFile headers and the `aviplay` library, then publishes compatibility variables for older projects that still depend on this Linux-centric AVI codec support stack.

## Important APIs/Data Structures

- Platform gate:
  discovery only runs inside `if(UNIX)`.
- Search primitives:
  `find_path(AVIFILE_INCLUDE_DIR avifile.h PATH_SUFFIXES ...)` and `find_library(AVIFILE_AVIPLAY_LIBRARY aviplay aviplay-0.7 PATH_SUFFIXES avifile/lib)`.
- Result handling:
  `find_package_handle_standard_args(AVIFile REQUIRED_VARS AVIFILE_AVIPLAY_LIBRARY AVIFILE_INCLUDE_DIR)`.
- Exported variables:
  `AVIFile_FOUND`, deprecated `AVIFILE_FOUND`, `AVIFILE_LIBRARIES`, and `AVIFILE_DEFINITIONS`.

## Control Flow

- On non-Unix platforms, the module performs no discovery and falls through to the standard-args phase with empty variables.
- On Unix, it searches a small set of header and library suffix patterns associated with common AVIFile installs.
- `find_package_handle_standard_args()` derives `AVIFile_FOUND` from the include directory and library result.
- If found, the module sets `AVIFILE_LIBRARIES` to the located `aviplay` library and initializes `AVIFILE_DEFINITIONS` to an empty string.
- The two cache variables are marked advanced at the end.

## Dependencies

- Built-in CMake commands:
  `find_path`, `find_library`, `mark_as_advanced`.
- Support module:
  `FindPackageHandleStandardArgs`.
- Host assumption:
  AVIFile is treated as a Unix-only dependency.

## Integration Points

- Older projects typically use `find_package(AVIFile)` and then consume `AVIFILE_LIBRARIES` directly.
- The module documentation suggests that downstream projects create their own interface imported target if desired, because the module itself does not provide one.
- Since Windows has native AVI support, the module is intentionally peripheral in cross-platform builds and mostly relevant to Linux/Unix compatibility code.

## Risks

- The search logic is narrow and tied to older AVIFile naming/layout conventions, so distribution-specific packaging differences may not be detected.
- Non-Unix hosts effectively cannot succeed through this module, which is correct for its intended domain but can surprise generic build scripts.
- `AVIFILE_DEFINITIONS` is always an empty string here, so any compile definitions required by unusual AVIFile builds would have to be supplied elsewhere.

## Test/Build Signals

- Positive signal:
  `AVIFile_FOUND` true with populated `AVIFILE_INCLUDE_DIR` and `AVIFILE_AVIPLAY_LIBRARY`.
- Negative signal:
  standard-args failure when the Unix search does not locate both pieces, or when the module is evaluated on non-Unix systems.
- There are no compile probes or version checks; the module’s outcome is purely path-based.
