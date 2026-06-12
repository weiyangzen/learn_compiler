# Research: sources/cmake/Packaging/QtSDK/ToolsCMakeXX.cmake

## Purpose
Defines CPack/IFW packaging metadata for shipping CMake as a Qt SDK tools component, parameterized by the current CMake version.

## Important APIs/Data Structures
- Includes `../../Source/CMakeVersion.cmake`.
- Cache variables:
  `CMake_INSTALL_INFIX`,
  `CMake_IFW_ROOT_COMPONENT_*`,
  `CPACK_GENERATOR`,
  `CPACK_PACKAGE_FILE_NAME`,
  `CPACK_TOPLEVEL_TAG`,
  `CPACK_IFW_DOWNLOAD_ALL`,
  `CPACK_DOWNLOAD_SITE`.

## Control Flow
- Loads version variables.
- Computes install infix and IFW component identifiers/display strings from `CMake_VERSION_MAJOR`, `CMake_VERSION_MINOR`, and `CMake_VERSION_PATCH`.
- Sets CPack generator and repository-related cache values for IFW packaging.

## Dependencies
- Depends on `Source/CMakeVersion.cmake`.
- Assumes the surrounding packaging pipeline uses CPack IFW conventions and the referenced QtScript template file.

## Integration Points
- Intended to be included by Qt SDK packaging jobs that create an installer framework repository/component for CMake.

## Risks
- The description uses `CMake_VERSION_PATH`, which appears to be a typo for `CMake_VERSION_PATCH`; that can yield an empty or wrong description string.
- Hard-coded local download site paths assume a particular binary-directory packaging layout.

## Test/Build Signals
- Successful inclusion populates cache values consumed later by CPack; there is no direct build action here.
