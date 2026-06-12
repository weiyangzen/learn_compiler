# Research: sources/cmake/Modules/FindPython3.cmake

## Purpose
`FindPython3.cmake` is the Python 3 counterpart to `FindPython2.cmake`. This file provides the public module surface, records Python-3-specific feature expectations such as SABI support and free-threaded metadata, and delegates all artifact discovery to the shared Python support module.

## Important APIs/data structures
- `Python3_ARTIFACTS_PREFIX` lets a caller create alternate result namespaces such as `Python3_HOST_*`.
- `_PYTHON_BASE`, `_PYTHON_PREFIX`, and `_${_PYTHON_PREFIX}_REQUIRED_VERSION_MAJOR` coordinate the delegated search.
- `Python3_add_library` is published dynamically when delegated helper `__<prefix>_add_library` exists; the public macro can forward module, embed, and SABI-related options.

## Control flow
The module computes the effective result prefix, sets the required major version to `3`, includes `FindPython/Support.cmake`, and conditionally creates a forwarding `<prefix>_add_library` macro. The file does not implement the actual searches for interpreter, compiler, headers, NumPy, or libraries; it only parameterizes and exposes them.

## Dependencies
- Direct include dependency on `${CMAKE_CURRENT_LIST_DIR}/FindPython/Support.cmake`.
- Behavioral dependency on the policy and component rules described in the embedded documentation, including ABI selection, SABI handling, cross-compilation semantics, and virtualenv behavior.

## Integration points
- Entry point for `find_package(Python3 ...)` with component sets such as `Interpreter`, `Development`, `Development.SABIModule`, and `NumPy`.
- Supports multi-call integration via `Python3_ARTIFACTS_PREFIX`, which is important for host/target split configuration.
- Publishes `Python3_add_library`, which is the main extension-building integration point for downstream projects.

## Risks
- Like `FindPython2.cmake`, this file is mostly a dispatcher; most failure modes originate in the delegated support layer, not in the wrapper.
- The documented surface is broad, so consumers may assume all listed features are implemented locally when they are not.
- ABI and SABI selection create subtle configuration risks on platforms with multiple interpreter builds.

## Test/build signals
- Local success indicators are limited to successful inclusion of the support module and creation of `Python3_add_library`.
- Functional discovery signals such as `Python3_FOUND`, `Python3_SOABI`, `Python3_SOSABI`, and imported targets are produced downstream, not in this file.
- No local `execute_process`, header parsing, or `try_compile` logic exists here.
