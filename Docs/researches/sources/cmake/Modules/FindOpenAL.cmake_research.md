# Research: sources/cmake/Modules/FindOpenAL.cmake

## Purpose

`FindOpenAL.cmake` locates the OpenAL headers and library and exports a single imported target for consumers. It is a straightforward path-based finder with a few platform-specific hints.

## Important APIs/data structures

- Public entry point: `find_package(OpenAL)`.
- Imported target: `OpenAL::OpenAL`.
- Result/cache variables:
  - `OpenAL_FOUND`
  - `OPENAL_INCLUDE_DIR`
  - `OPENAL_LIBRARY`
- Uses `find_path`, `find_library`, and `find_package_handle_standard_args`.

## Control flow

1. Search for `al.h` with hints from `ENV{OPENALDIR}`, common framework roots, `/opt`, and a Creative Labs Windows registry key.
2. Pick an architecture-specific library suffix directory on Windows (`libs/Win64` vs `libs/Win32`).
3. Search for a library named `OpenAL`, `al`, `openal`, or `OpenAL32` using the same hint roots plus the architecture suffix.
4. Finalize with `find_package_handle_standard_args`.
5. If found, create `OpenAL::OpenAL` with imported location and include directories.

## Dependencies

- Includes `FindPackageHandleStandardArgs`.
- Depends on filesystem search plus a Windows registry hint for one SDK family.

## Integration points

- Downstream projects are expected to link `OpenAL::OpenAL`.
- The module documents a portability convention around including `al.h` directly rather than assuming `AL/al.h`.
- `ENV{OPENALDIR}` is the main user override for nonstandard installations.

## Risks

- The module does not validate that the chosen header layout matches the chosen library vendor.
- Discovery logic is shallow and path-based, with no compile probe.
- Windows registry support is narrowly tailored to a legacy Creative Labs installer path.

## Test/build signals

- Success is based on locating both the header and the library.
- Imported target creation is the final signal for consumers; there is no ABI or compile validation step.
