# Research: sources/cmake/Modules/FindPython.cmake

## Purpose

`FindPython.cmake` is the public entry module for `find_package(Python ...)`. Its job is mostly orchestration rather than discovery logic. The file exposes the user-facing contract through extensive embedded documentation, computes which Python major version(s) should be searched, delegates the real artifact search to `FindPython/Support.cmake`, and normalizes the final package result and helper macro export.

## Important APIs/Data Structures

- `find_package(Python [<version>] [COMPONENTS ...])`: the primary consumer API documented and implemented by this module.
- `Python_ARTIFACTS_PREFIX`: alters `_PYTHON_PREFIX` so multiple `find_package(Python ...)` calls in one directory can coexist with isolated variables/targets.
- Internal dispatch state:
  - `_PYTHON_BASE` is fixed to `Python`.
  - `_PYTHON_PREFIX` is either `Python` or `Python${Python_ARTIFACTS_PREFIX}`.
  - `_${_PYTHON_PREFIX}_REQUIRED_VERSION_MAJOR` stores an exact major version search target.
  - `_${_PYTHON_PREFIX}_REQUIRED_VERSIONS` stores fallback major-version candidates, normally `3;2`.
  - `_${_PYTHON_PREFIX}_INPUT_VARS` and `_${_PYTHON_PREFIX}_CACHED_VARS` support cleanup between fallback attempts.
- `find_package_handle_standard_args(...)`: used both after delegated searches and for direct failure reporting when the requested version range excludes supported majors.
- `${_PYTHON_PREFIX}_add_library`: exported as a macro alias around `__${_PYTHON_PREFIX}_add_library` if the support module defined the implementation.

## Control Flow

1. The file pushes CMake policy state and enables `CMP0124` for `foreach()` scoping.
2. It derives `_PYTHON_PREFIX`, allowing prefixed artifact namespaces.
3. It resolves version intent:
   - If `Python_FIND_VERSION_RANGE` is set, it computes which supported majors (`3`, `2`) fall inside the range.
   - If an exact or minimum version was requested, it sets `_REQUIRED_VERSION_MAJOR` from `Python_FIND_VERSION_MAJOR`.
   - Otherwise it defaults to trying Python 3 first, then Python 2.
4. If one major version is determined, it includes `FindPython/Support.cmake` once.
5. If multiple majors are candidates, it temporarily forces quiet/non-required mode, iterates majors in order, includes `Support.cmake` for each, and stops on the first success or final candidate.
6. Between fallback attempts, it clears user-unset input variables and cached search artifacts so the next search starts cleanly.
7. It restores the caller’s original `Python_FIND_QUIETLY` and `Python_FIND_REQUIRED` state, then runs `find_package_handle_standard_args` again when needed so the user gets a single final success/failure message.
8. If the support module published `__${_PYTHON_PREFIX}_add_library`, this file emits the public `${_PYTHON_PREFIX}_add_library` macro wrapper.
9. It unsets internal dispatch variables and pops the policy stack.

## Dependencies

- Hard dependency on [`sources/cmake/Modules/FindPython/Support.cmake`](/home/sansha-2/Github/learn_compiler/sources/cmake/Modules/FindPython/Support.cmake), which performs all concrete interpreter/compiler/library/include/NumPy detection.
- Depends on `FindPackageHandleStandardArgs`, both directly and transitively through the support file.
- Depends on standard `find_package` version-range variables such as `Python_FIND_VERSION`, `Python_FIND_VERSION_RANGE`, `Python_FIND_VERSION_MIN_MAJOR`, and `Python_FIND_VERSION_MAX`.
- Relies on CMake policy behavior to keep loop variables scoped and final module state predictable.

## Integration Points

- This file is the stable module boundary that end users call through `find_package(Python ...)`.
- It passes state into `Support.cmake` through shared variables rather than function arguments, so the included file behaves like an extension of the same module scope.
- It supports multi-call integration through `Python_ARTIFACTS_PREFIX`, which lets one configure host and target Python artifacts in the same project without target/variable collisions.
- The exported `${_PYTHON_PREFIX}_add_library` helper becomes part of the consuming project API when the support module creates its backing implementation.

## Risks

- The wrapper relies on mutable global/module variables and repeated `include(...)` execution. Incorrect cleanup between fallback major-version attempts could leak artifacts from a failed Python 3 probe into a Python 2 probe or vice versa.
- The fallback loop preserves only a subset of user inputs explicitly. If new artifact variables are added in the support layer but not included in cleanup lists, stale cache state could bias later attempts.
- Since the real logic is in `Support.cmake`, correctness depends on synchronized assumptions between the wrapper and support file, especially around `_PYTHON_PREFIX`, required-version state, and cached variable naming.
- Multi-call behavior with `Python_ARTIFACTS_PREFIX` is useful but fragile because the unprefixed `_FOUND` variables are still rewritten on each call for compatibility.

## Test/Build Signals

- The embedded documentation is itself a maintenance signal: it advertises imported targets, result variables, policies (`CMP0190`, `CMP0201`, `CMP0094`), and helper command behavior that the support implementation must satisfy.
- The code explicitly distinguishes three observable outcomes:
  - direct success from one `Support.cmake` inclusion,
  - fallback success after trying multiple majors,
  - immediate failure when the requested version range excludes supported majors.
- Repeated use of `find_package_handle_standard_args` is the main build-time signal path. Consumers will see standardized `FOUND` values, component gating, version checks, and final messages through this mechanism.
