# Research: sources/cmake/Modules/FindPython2.cmake

## Purpose
`FindPython2.cmake` is the CMake-facing entry point for locating Python 2 artifacts. In this file itself, the implementation is intentionally thin: it sets the Python major-version contract, supports a custom artifacts prefix, and delegates actual discovery and target creation to `FindPython/Support.cmake`.

## Important APIs/data structures
- `Python2_ARTIFACTS_PREFIX` selects an alternate prefix for result variables and helper commands, allowing multiple `find_package(Python2 ...)` calls with distinct namespaces.
- `_PYTHON_BASE`, `_PYTHON_PREFIX`, and `_${_PYTHON_PREFIX}_REQUIRED_VERSION_MAJOR` are the only local control variables; they define the delegated search context.
- `Python2_add_library` is synthesized via `cmake_language(EVAL CODE ...)` if the delegated helper exported `__<prefix>_add_library`.

## Control flow
The module computes the effective prefix as either `Python2` or `Python2${Python2_ARTIFACTS_PREFIX}`. It sets the required major version to `2`, includes `FindPython/Support.cmake`, and then conditionally publishes a public `<prefix>_add_library` macro that forwards to the delegated private helper. The file ends by unsetting its temporary coordination variables.

## Dependencies
- Hard dependency on `${CMAKE_CURRENT_LIST_DIR}/FindPython/Support.cmake`.
- Semantic dependencies on current CMake policies documented in the module header, especially cross-compiling and component-behavior policies, but those policies are enforced in delegated code rather than here.

## Integration points
- Consumed through `find_package(Python2 [version] [COMPONENTS ...])`.
- Integrates with callers that need prefixed results for host/target split lookups, especially cross-compilation workflows.
- Exposes `Python2_add_library` only when the included support layer defines the private implementation hook.

## Risks
- Nearly all behavior lives outside this file, so reading it alone can overstate how much work it does; incorrect conclusions are likely if the delegated support file is not considered.
- Prefix-based multiplexing is powerful but makes debugging harder because the effective variable names change by call site.
- Python 2 is legacy; the wrapper still exposes modern CMake surface area, but any successful lookup depends on old runtimes still being installed.

## Test/build signals
- The main build-time signal in this file is whether `FindPython/Support.cmake` defines `__Python2_add_library` or its prefixed variant.
- Successful configuration also depends on delegated population of `Python2_FOUND` and related component variables.
- No direct probes, compiles, or executable invocations occur in this wrapper file itself.
