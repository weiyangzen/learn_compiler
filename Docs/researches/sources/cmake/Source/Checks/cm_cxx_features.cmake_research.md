# Research: sources/cmake/Source/Checks/cm_cxx_features.cmake

## Purpose
Centralizes configure-time probing for specific C++ library/language features that the project depends on, including workarounds for noisy or misleading compiler output.

## Important APIs/Data Structures
- The main API is `function(cm_check_cxx_feature name)`, which drives `try_compile` or `try_run` against `cm_cxx_<name>.cxx` probe sources.
- Important state includes cached `CMake_HAVE_CXX_<FEATURE>` results and the transient `cm_check_cxx_feature_LINK_LIBRARIES` override used for atomics.
- The script explicitly probes `make_unique`, `unique_ptr`, `filesystem`, `atomic_builtin`, and `atomic_lib`.

## Control Flow
- For each feature, the helper decides whether to `try_compile` or `try_run`, passes through the active `CMAKE_CXX_STANDARD` if set, and captures the full build output.
- It aggressively filters unrelated warnings from Ninja, MSBuild, MSVC, Xcode, distcc, ld, and several compiler-specific cases so feature availability is not masked by ambient noise.
- Any remaining warning text causes the feature to be treated as unavailable, after which the script logs output to `CMakeOutput.log` or `CMakeError.log` and caches the result.

## Dependencies
- Depends on `cm_message_checks_compat.cmake`, the individual `cm_cxx_*.cxx` probe sources, and CMake’s `try_compile`/`try_run` machinery.

## Integration Points
- This script is the shared feature gate used by the broader build to decide whether optional or required C++ facilities are safe to rely on.
- The filesystem probe uses `try_run` when possible because compile success alone is not enough to catch known implementation bugs.

## Risks
- The warning-filter list is deliberately pragmatic but high-maintenance; new toolchain noise can cause false negatives until filtered.
- Results are architecture- and platform-sensitive, especially for atomics and filesystem.
- Because warnings are treated as failure, user-supplied flags can unexpectedly disable a feature check.

## Test/Build Signals
- Strong signals are cached `CMake_HAVE_CXX_*` results plus detailed compiler output captured in the standard CMake logs.
