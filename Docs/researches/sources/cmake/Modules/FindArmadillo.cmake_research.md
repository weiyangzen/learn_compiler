# Research: sources/cmake/Modules/FindArmadillo.cmake

## Purpose

`FindArmadillo.cmake` locates the Armadillo C++ linear algebra library, extracts version metadata from headers, determines whether the library uses the Armadillo wrapper library or direct backend linkage, and assembles the full set of libraries required by downstream consumers.

## Important APIs/Data Structures

- Primary discovery:
  `find_path(ARMADILLO_INCLUDE_DIR NAMES armadillo ...)`.
- Version parsing:
  `file(STRINGS ... armadillo_bits/arma_version.hpp ...)` and regex extraction into `ARMADILLO_VERSION_MAJOR`, `ARMADILLO_VERSION_MINOR`, `ARMADILLO_VERSION_PATCH`, `Armadillo_VERSION`, and `Armadillo_VERSION_NAME`.
- Configuration parsing:
  `file(STRINGS ... armadillo_bits/config.hpp ...)` looks for `ARMA_USE_WRAPPER`, `ARMA_USE_LAPACK`, `ARMA_USE_BLAS`, `ARMA_USE_ARPACK`, and `ARMA_USE_HDF5`.
- Optional wrapper-library discovery:
  `find_library(ARMADILLO_LIBRARY NAMES armadillo ...)`.
- Backend discovery:
  conditional `find_package(LAPACK QUIET)`, `find_package(BLAS QUIET)`, `find_package(ARPACK QUIET)`, and `find_package(HDF5 QUIET)`.
- Result handling:
  `find_package_handle_standard_args(Armadillo REQUIRED_VARS ARMADILLO_INCLUDE_DIR ${_ARMA_REQUIRED_VARS} VERSION_VAR Armadillo_VERSION)`.
- Exported variables:
  `Armadillo_FOUND`, `ARMADILLO_INCLUDE_DIRS`, `ARMADILLO_LIBRARIES`, plus multiple deprecated compatibility version variables.

## Control Flow

- The module pushes policy scope and sets `CMP0159 NEW` for reliable regex-match variable behavior.
- It first locates the main include directory.
- If found, it initializes version fields to a safe “early release” fallback, then overrides them by parsing `arma_version.hpp` when present.
- It separately parses `config.hpp` to determine whether Armadillo expects the wrapper library or direct linkage to backend math libraries.
- If `ARMA_USE_WRAPPER` is set, it searches for `libarmadillo` and records it as a required variable.
- If wrapper mode is disabled, or if the compiler is MSVC, it iterates over enabled backend features and searches for the corresponding packages, adding each package’s `_FOUND` variable as a required dependency and appending discovered libraries to `_ARMA_SUPPORT_LIBRARIES`.
- `find_package_handle_standard_args()` computes final package status from the include directory plus whatever wrapper/backend requirements were inferred.
- On success, the module assembles `ARMADILLO_INCLUDE_DIRS` and concatenates the wrapper library with any support libraries into `ARMADILLO_LIBRARIES`.
- Internal helper variables are unset before leaving the policy scope.

## Dependencies

- Built-in CMake commands:
  `find_path`, `find_library`, `file(STRINGS)`, `string(REGEX ...)`, `find_package`, and `unset`.
- Support module:
  `FindPackageHandleStandardArgs`.
- Optional downstream find-modules/packages:
  `LAPACK`, `BLAS`, `ARPACK`, and `HDF5`.
- Armadillo header layout assumptions:
  `armadillo_bits/arma_version.hpp` and `armadillo_bits/config.hpp`.

## Integration Points

- Consumer projects usually call `find_package(Armadillo)` and then link with `ARMADILLO_LIBRARIES` or a project-defined imported target.
- This module integrates directly with other math-library find-modules, especially `FindBLAS.cmake`, when Armadillo is configured without the wrapper library.
- Version-aware dependencies can use the modern `Armadillo_VERSION` and `Armadillo_VERSION_NAME` fields.

## Risks

- Discovery behavior is driven by Armadillo’s installed headers. If `config.hpp` or `arma_version.hpp` is missing or patched unusually by a distro, required backend inference or version reporting can become incomplete.
- On MSVC, the module forces direct dependency discovery even when wrapper mode is enabled because transitive linking through the wrapper is treated as unreliable.
- Backend requirements are inferred from compile-time macros, so a mismatch between headers and the actual packaged libraries can produce false success or failure.
- The module does not create an imported target itself, leaving target modeling to downstream code or newer CMake versions outside this file.

## Test/Build Signals

- Positive signal:
  `Armadillo_FOUND` true, non-empty `ARMADILLO_INCLUDE_DIRS`, and a coherent `ARMADILLO_LIBRARIES` list.
- Negative signal:
  failure from the standard-args helper if the include directory is missing or any inferred required backend package is absent.
- Version signal:
  populated `Armadillo_VERSION` / `Armadillo_VERSION_NAME` confirms the header parsing path succeeded.
