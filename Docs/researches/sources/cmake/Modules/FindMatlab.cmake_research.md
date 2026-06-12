# Research: sources/cmake/Modules/FindMatlab.cmake

## Purpose

`FindMatlab.cmake` is a large CMake find module for locating MATLAB or the MATLAB Runtime (MCR), resolving version and installation roots across Windows, macOS, and PATH-based Unix discovery, finding headers/libraries/tools, and exposing helper functions for MEX targets and MATLAB-driven tests.

## Important APIs/data structures

- Public discovery entry point: `find_package(Matlab [COMPONENTS ...])`.
- Public helper APIs:
  - `matlab_get_version_from_release_name`
  - `matlab_get_release_name_from_version`
  - `matlab_extract_all_installed_versions_from_registry`
  - `matlab_get_all_valid_matlab_roots_from_registry`
  - `matlab_get_mex_suffix`
  - `matlab_get_version_from_matlab_run`
  - `matlab_add_unit_test`
  - `matlab_add_mex`
- Imported targets: `Matlab::mx`, `Matlab::mex`, `Matlab::eng`, `Matlab::mat`, `Matlab::MatlabEngine`, `Matlab::MatlabDataArray`.
- Key variables/data:
  - `MATLAB_VERSIONS_MAPPING` maps release names like `R2024b` to numeric versions.
  - `Matlab_ROOT_DIR`, `Matlab_VERSION_STRING`, `Matlab_Or_MCR`, `Matlab_INCLUDE_DIRS`, `Matlab_LIBRARIES`.
  - Component-specific variables for engines, compiler tools, and Simulink includes.

## Control flow

The module has two major halves: discovery and build integration.

1. It sets up version mapping, a temporary folder for MATLAB invocations, and registry/path helper functions.
2. It builds a list of possible installation roots:
   - explicit `Matlab_ROOT_DIR` or `ENV{Matlab_ROOT}`,
   - Windows registry enumeration,
   - macOS `/Applications` heuristics,
   - PATH fallback via `matlab` or `mex`.
3. It selects the first root satisfying version constraints, caches root/version state, and invalidates stale cached variables if the root changes.
4. It refines unknown versions by reading `VersionInfo.xml` or, if necessary, launching MATLAB and scraping a log file.
5. It computes platform-specific binary/library directories and locates core headers and libraries, plus optional components such as `ENG_LIBRARY`, `MAT_LIBRARY`, `SIMULINK`, `MAIN_PROGRAM`, `MEX_COMPILER`, and `MCC_COMPILER`.
6. It creates imported targets for discovered libraries and finalizes with `find_package_handle_standard_args`.
7. Separately, `matlab_add_unit_test` emits a CTest entry that drives MATLAB via `MatlabTestsRedirect.cmake`, and `matlab_add_mex` creates a properly named MEX library/executable target with MATLAB-specific sources, flags, exports, and documentation copying.

## Dependencies

- Includes `FindPackageHandleStandardArgs`.
- Optionally pulls `Threads` on non-Windows/non-Apple platforms because MEX files may need pthreads.
- Uses platform services such as Windows registry queries, `VersionInfo.xml`, external MATLAB tools (`matlab`, `mex`, `mexext`, `mcc`), and helper scripts such as `MatlabTestsRedirect.cmake`.
- Depends on numerous CMake primitives: `find_program`, `find_library`, `find_path`, `execute_process`, `cmake_host_system_information`, `add_test`, `add_library`, `add_executable`, and cache state management.

## Integration points

- Downstream projects consume imported targets and variables after `find_package(Matlab ...)`.
- `matlab_add_mex` integrates MATLAB ABI requirements directly into normal CMake target creation.
- `matlab_add_unit_test` bridges CTest and a MATLAB session.
- Root/version detection integrates with user-supplied cache variables, environment variables, and host-specific installation metadata.

## Risks

- Discovery logic is platform-heavy and heuristic-heavy; registry changes, installation layout changes, or wrapper scripts can break it.
- Version detection by launching MATLAB is slow and operationally brittle, especially on headless, HPC, or licensed environments.
- The module caches aggressively for performance, which means root changes can leave stale state if invalidation paths miss a variable.
- `matlab_add_mex` embeds platform- and version-specific linker/export behavior; changes in MATLAB's ABI packaging can regress builds silently.
- MCR and full MATLAB are handled together but expose different capabilities, so component expectations can be easy to misuse.

## Test/build signals

- Discovery success is finalized through `find_package_handle_standard_args` with version-range and component handling.
- `matlab_get_version_from_matlab_run` uses a generated log file as the primary signal when direct process output is unreliable.
- `matlab_add_unit_test` converts MATLAB test execution into CTest signals.
- `matlab_add_mex` encodes MATLAB-specific build signals in the produced MEX suffix, exported symbols, version source stubs, and linked libraries.
