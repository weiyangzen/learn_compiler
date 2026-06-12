# Research: sources/cmake/Modules/FindPythonLibs.cmake

## Purpose
`FindPythonLibs.cmake` is the legacy companion to `FindPythonInterp.cmake`. It locates Python headers and link libraries, derives version information, and produces the old `PYTHON_LIBRARIES` and `PYTHON_INCLUDE_DIRS` outputs used by pre-3.12 CMake projects.

## Important APIs/data structures
- Policy gates: `CMP0148` can remove the module; `CMP0159` is set `NEW` so `file(STRINGS ... REGEX ...)` updates match groups reliably.
- `_Python_LIBRARY_PATH_HINT` is derived from `PYTHON_EXECUTABLE` and biases library lookup.
- `_Python_VERSIONS` merges `Python_ADDITIONAL_VERSIONS`, interpreter-derived version hints, and stock version lists.
- Architecture selectors `_PYTHON_ARCH` and `_PYTHON_ARCH2` steer Windows registry/library paths.
- Result variables are `PYTHON_LIBRARY`, `PYTHON_INCLUDE_DIR`, `PYTHON_LIBRARIES`, `PYTHON_INCLUDE_DIRS`, and `PYTHONLIBS_VERSION_STRING`.

## Control flow
The module first enforces policy availability and honors `_FindPythonLibs_testing`. It derives a library-path hint from `PYTHON_EXECUTABLE`, includes `CMakeFindFrameworks.cmake` to support Apple framework discovery, and then constructs version and architecture search lists. For each candidate version it probes debug and release libraries, include directories, and platform-specific paths. It also parses headers and library names to derive version data before handing the final decision to `find_package_handle_standard_args`.

## Dependencies
- Includes `CMakeFindFrameworks.cmake` under a policy block to support framework detection.
- Uses `find_library`, `find_path`, `execute_process`, and Windows registry search paths.
- Depends on `FindPackageHandleStandardArgs`.
- Cooperates with `FindPythonInterp.cmake` via `PYTHON_EXECUTABLE` and `PYTHON_VERSION_*`.

## Integration points
- Classic downstream consumption is `target_link_libraries(... ${PYTHON_LIBRARIES})` and `target_include_directories(... ${PYTHON_INCLUDE_DIRS})`.
- Intended to follow `find_package(PythonInterp)` so interpreter and development artifacts stay aligned.
- Exposes backward-compatibility aliases such as `PYTHON_INCLUDE_PATH` and `PYTHON_DEBUG_LIBRARIES`.

## Risks
- The module contains substantial platform branching and version heuristics, so unusual Python packaging layouts can confuse it.
- It relies on inferred architecture when `CMAKE_SIZEOF_VOID_P` is unset, including an interpreter probe that may fail or be unavailable in cross-build contexts.
- Because the module is deprecated and policy-gated, it is a compatibility path rather than a stable long-term integration surface.

## Test/build signals
- Successful discovery depends on both header and library probes plus final `find_package_handle_standard_args`.
- Version/architecture extraction from headers, filenames, and interpreter output provides consistency checks during configuration.
- The `_FindPythonLibs_testing` escape hatch is a dedicated module-test hook.
