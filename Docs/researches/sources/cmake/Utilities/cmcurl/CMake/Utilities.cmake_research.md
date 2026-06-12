# Research: sources/cmake/Utilities/cmcurl/CMake/Utilities.cmake

## Purpose
This file provides small utility functions used by curl's CMake build for boolean counting and verbose introspection of variables and targets. It is support infrastructure rather than a feature-definition module.

## Important APIs/data structures
- `function(curl_count_true _output_count_var ...)`: counts how many named variables in `ARGN` evaluate to true and returns the count via `PARENT_SCOPE`.
- `function(curl_dumpvars)`: walks all defined CMake variables and prints their values, cache type, and advanced status.
- `function(curl_dumptargetprops _target)`: enumerates target properties for a target and prints values for properties that are set.
- `_cmake_property_list`: derived from `cmake --help-property-list` and used as the property iteration source in `curl_dumptargetprops`.

## Control flow
`curl_count_true` iterates over each variable name passed in `ARGN`, increments a counter when the referenced variable is truthy, then writes the final count back to the caller's scope. `curl_dumpvars` obtains the global variable list from `get_cmake_property(VARIABLES)` and prints each variable with cache metadata when present.

`curl_dumptargetprops` first verifies that the CMake version is at least 3.19 and that the target exists. It shells out to `cmake --help-property-list`, deduplicates the property names, removes unsupported location-style properties for non-imported targets, then prints every property currently set on the target, expanding `<CONFIG>` placeholders across standard build configurations.

## Dependencies
- General CMake built-ins: `get_cmake_property`, `get_property`, `get_target_property`, `execute_process`, `message`, `math`, `list`, `string`.
- Runtime dependency on the current `cmake` executable for `curl_dumptargetprops`.
- Callers must pass variable names, not raw boolean expressions, to `curl_count_true`.

## Integration points
- Included near the top of [sources/cmake/Utilities/cmcurl/CMakeLists.txt](/home/sansha-2/Github/learn_compiler/sources/cmake/Utilities/cmcurl/CMakeLists.txt:209).
- `curl_count_true` is used by `CMakeLists.txt` to count enabled SSL backend options around the TLS configuration section at [CMakeLists.txt](/home/sansha-2/Github/learn_compiler/sources/cmake/Utilities/cmcurl/CMakeLists.txt:945).
- `curl_dumpvars` and `curl_dumptargetprops` are diagnostic helpers; no invocation appears in the listed files, so they are available for ad hoc debugging rather than part of the normal in-tree `cmcurl` path.

## Risks
- `curl_count_true` dereferences arguments as variable names, so passing an undefined or malformed name can produce surprising truthiness behavior.
- `curl_dumpvars` can generate extremely large configure logs and may expose cache contents or paths that are noisy in CI.
- `curl_dumptargetprops` depends on the textual output format of `cmake --help-property-list`; if CMake changes that output, the property enumeration logic could degrade.
- `curl_dumptargetprops` only expands four hard-coded configuration names, so custom configuration names would be missed.

## Test/build signals
- `curl_count_true` affects configure decisions indirectly through the count it returns to callers.
- `curl_dumpvars` brackets output with `::group::` and `::endgroup::`, which is tailored for CI log folding.
- `curl_dumptargetprops` prints only when the target exists and the CMake version requirement is met, making it a safe optional debugging tool during configure-time diagnosis.
