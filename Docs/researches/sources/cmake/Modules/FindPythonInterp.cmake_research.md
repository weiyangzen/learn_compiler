# Research: sources/cmake/Modules/FindPythonInterp.cmake

## Purpose
`FindPythonInterp.cmake` is the legacy interpreter-only finder for Python. It predates the unified `FindPython*` family, remains available only when policy `CMP0148` is not `NEW`, and focuses on resolving `PYTHON_EXECUTABLE` plus version metadata.

## Important APIs/data structures
- Policy gate: `cmake_policy(GET CMP0148 ...)` can hard-fail the module before any search occurs.
- Version candidate lists `_PYTHON1_VERSIONS`, `_PYTHON2_VERSIONS`, `_PYTHON3_VERSIONS` drive search order.
- `Python_ADDITIONAL_VERSIONS` and existing `PYTHONLIBS_VERSION_STRING` influence the ordered `_Python_VERSIONS` list.
- Result variables are `PYTHON_EXECUTABLE`, `PYTHON_VERSION_STRING`, `PYTHON_VERSION_MAJOR`, `PYTHON_VERSION_MINOR`, and `PYTHON_VERSION_PATCH`.

## Control flow
The module first aborts if policy `CMP0148` removed it, or returns early under the `_FindPythonInterp_testing` hook. It builds candidate executable names from the requested version, probes them with `find_program`, and if necessary iterates a version list with registry hints on Windows. Once an interpreter is found, it runs small Python snippets through `execute_process` to extract `sys.version_info`, with an older `sys.version` fallback for very old interpreters. `find_package_handle_standard_args` then finalizes `PythonInterp_FOUND`.

## Dependencies
- Uses `find_program`, Windows registry path syntax, and `execute_process` for interpreter interrogation.
- Depends on `FindPackageHandleStandardArgs`.
- Loosely coupled to `FindPythonLibs.cmake` through shared variables such as `PYTHONLIBS_VERSION_STRING`.

## Integration points
- Intended to be called before `find_package(PythonLibs)` so the library finder can stay version-consistent with the interpreter.
- Exposes only legacy `PYTHON_*` variables, which many older `CMakeLists.txt` files still consume directly.
- Contains a `_FindPythonInterp_testing` include guard used by CMake’s own module tests.

## Risks
- The search may accept an unsuffixed `python` executable even when a version was requested, which the module documentation explicitly calls out as a limitation.
- Very old fallback logic means the module tolerates antiquated interpreters, but accuracy degrades if version probing fails.
- This module is deprecated and policy-gated, so new projects relying on it will become less portable across newer CMake policy settings.

## Test/build signals
- Successful `execute_process` calls against the located interpreter are the strongest correctness signal.
- `find_package_handle_standard_args(PythonInterp ... VERSION_VAR PYTHON_VERSION_STRING)` turns version parsing into the final found/not-found decision.
- The `_FindPythonInterp_testing` switch provides a module-level signal path for CMake’s test harness without performing a real search.
