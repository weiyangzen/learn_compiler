# Research: sources/cmake/Modules/CMakeFindFrameworks.cmake

## Purpose
This deprecated helper scans conventional macOS framework locations and returns matching `<name>.framework` directories. In modern CMake it survives mostly for backward compatibility and is gated by policy `CMP0173`.

## Important APIs/data structures
Its effective API is the macro `CMAKE_FIND_FRAMEWORKS(fwk)`, which populates `${fwk}_FRAMEWORKS`. Inputs include `CMAKE_FRAMEWORK_PATH`, environment `CMAKE_FRAMEWORK_PATH`, `CMAKE_FIND_FRAMEWORK_EXTRA_LOCATIONS`, `CMAKE_SYSTEM_FRAMEWORK_PATH`, and `CMAKE_SYSTEM_PROCESSOR` for Homebrew path selection.

## Control flow
On load, the file checks `CMP0173`: `NEW` makes inclusion a fatal error, an unset policy produces an author warning, and only the legacy path continues. The macro then assembles a search list from explicit framework paths, `~/Library/Frameworks`, Homebrew's architecture-dependent Frameworks directory, system framework locations, and extra locations that already include the `.framework` suffix. It deduplicates the paths, filters to existing directories on Apple platforms, and stores the result in `${fwk}_FRAMEWORKS`.

## Dependencies
The file depends on Apple-style filesystem conventions, current policy state, and a caller that still wants raw framework directories instead of `find_library` results. No external commands are used.

## Integration points
Legacy project code can include this module and inspect `${fwk}_FRAMEWORKS` to build custom framework search or link logic. Modern code should use `find_library()`, which is why current integration is mostly a deprecation path rather than an active subsystem.

## Risks
The module is explicitly not maintained for newer framework handling semantics, so it can miss or misrepresent modern framework resolution cases. Policy `CMP0173` also means this helper can switch from warning to hard error depending on project policy state, making old code brittle across CMake upgrades.

## Test/build signals
Success on legacy policy settings yields a list of existing framework directories in `${fwk}_FRAMEWORKS`. Modern failure is explicit via the `CMP0173 NEW` fatal error, while softer issues appear as incomplete directory lists or an author warning about the helper's impending removal.
