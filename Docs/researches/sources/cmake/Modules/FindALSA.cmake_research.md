# Research: sources/cmake/Modules/FindALSA.cmake

## Purpose

`FindALSA.cmake` is a conventional CMake find-module for the ALSA userspace sound library (`asound`). It locates the header and library, extracts the version from ALSA headers when available, publishes standard result variables, and creates an imported target for consumers.

## Important APIs/Data Structures

- Discovery primitives:
  `find_path(ALSA_INCLUDE_DIR NAMES alsa/asoundlib.h)` and `find_library(ALSA_LIBRARY NAMES asound)`.
- Version extraction:
  `file(STRINGS ... version.h ...)` plus `string(REGEX REPLACE ...)` read `SND_LIB_VERSION_STR` from `alsa/version.h`.
- Result handling:
  `find_package_handle_standard_args(ALSA REQUIRED_VARS ALSA_LIBRARY ALSA_INCLUDE_DIR VERSION_VAR ALSA_VERSION)`.
- Exported variables:
  `ALSA_FOUND`, `ALSA_VERSION`, `ALSA_VERSION_STRING`, `ALSA_LIBRARIES`, and `ALSA_INCLUDE_DIRS`.
- Imported target:
  `ALSA::ALSA` of type `UNKNOWN IMPORTED`, with `INTERFACE_INCLUDE_DIRECTORIES` and `IMPORTED_LOCATION`.

## Control Flow

- The module pushes policy scope and sets `CMP0159 NEW` so `file(STRINGS ... REGEX ...)` updates `CMAKE_MATCH_<n>` consistently.
- It searches for the include directory and library path independently.
- If the include directory exists and contains `alsa/version.h`, it reads the version define and maps it to both the modern `ALSA_VERSION` and compatibility alias `ALSA_VERSION_STRING`.
- `find_package_handle_standard_args()` decides final found/not-found state from the header and library results.
- On success, the module assembles the consumer-facing include/library variables and lazily creates `ALSA::ALSA` if a target with that name does not already exist.
- Cache entries are marked advanced and the policy scope is popped at the end.

## Dependencies

- Built-in CMake commands:
  `find_path`, `find_library`, `file(STRINGS)`, `string(REGEX REPLACE)`, `add_library`, `set_target_properties`, and `set_property`.
- Support module:
  `FindPackageHandleStandardArgs`.
- ALSA installation layout assumption:
  headers under `alsa/` and version metadata in `alsa/version.h`.

## Integration Points

- Projects integrate via `find_package(ALSA)` and then either link with `ALSA::ALSA` or use `ALSA_LIBRARIES` / `ALSA_INCLUDE_DIRS` directly.
- Version-aware callers can rely on `ALSA_VERSION` for `find_package(ALSA <version>)` matching through the standard-args helper.
- The imported target is minimal and therefore composes cleanly with ordinary `target_link_libraries()` usage in downstream builds.

## Risks

- Version detection is header-driven, so nonstandard ALSA packaging that omits `alsa/version.h` still allows discovery but may not expose a version.
- The imported target uses `UNKNOWN IMPORTED`, which is standard for simple library discovery but does not encode static/shared semantics.
- Only a single library name (`asound`) is searched, so alternate packaging names or split-component setups are outside the module’s model.

## Test/Build Signals

- Positive signal:
  `ALSA_FOUND` true, non-empty `ALSA_LIBRARY` / `ALSA_INCLUDE_DIR`, and creation of `ALSA::ALSA`.
- Negative signal:
  standard-args failure if either the header or library is missing.
- Version signal:
  `ALSA_VERSION` being populated confirms that `alsa/version.h` was found and parsed successfully.
