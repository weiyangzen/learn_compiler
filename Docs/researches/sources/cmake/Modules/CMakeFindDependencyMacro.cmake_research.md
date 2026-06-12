# Research: sources/cmake/Modules/CMakeFindDependencyMacro.cmake

## Purpose
This module provides `find_dependency`, the standard helper used inside package configuration files to locate transitive dependencies while preserving the `QUIET` and `REQUIRED` semantics of the outer `find_package` call. It also adds a duplicate-call optimization to avoid repeated searches in diamond dependency graphs.

## Important APIs/data structures
The public macro is `find_dependency(dep [...])`. Internal helpers are `__find_dependency_common` and `__find_dependency_no_return`. Important state lives in SHA256-derived cache keys like `_CMAKE_<dep>_<hash>_FOUND`, the global property `_CMAKE_<dep>_TRANSITIVE_DEPENDENCY`, and outer-package variables such as `${CMAKE_FIND_PACKAGE_NAME}_FOUND` and `${CMAKE_FIND_PACKAGE_NAME}_NOT_FOUND_MESSAGE`.

## Control flow
The common helper computes forwarded `QUIET` and `REQUIRED` flags from the currently loading package, checks whether the dependency was already marked transitive, calls `find_package`, remembers the result under a hash of dependency name, arguments, and requiredness, and restores transitive state. `find_dependency` then uses that memoized result to skip repeated identical lookups; if a required dependency is missing, it sets an informative not-found message on the parent package and uses `return()` to stop processing the current config file immediately. The no-return variant exposes the same lookup behavior without the control-flow escape.

## Dependencies
This module depends on the package-config-file execution environment, especially `CMAKE_FIND_PACKAGE_NAME` and the package-specific `_FIND_QUIETLY` and `_FIND_REQUIRED` variables established by CMake's `find_package` machinery. It also requires `string(SHA256 ...)`, global properties, and standard `find_package` behavior.

## Integration points
Installed package config files include this module to express transitive dependencies in a way that integrates cleanly with `find_package`. The optimization layer matters for large dependency graphs because it reduces redundant package discovery work and stabilizes repeated config loading in one directory scope.

## Risks
The duplicate-call heuristic only hashes explicit arguments plus requiredness and cannot see ambient variables like `Foo_USE_STATIC_LIBS`, so packages that mutate global knobs between dependency calls can get stale or misleading reuse. The use of `return()` also makes the public macro unsuitable for Find modules, where callers may not expect control flow to abort the file.

## Test/build signals
Success is usually invisible beyond reduced repeated `find_package` work and correctly propagated dependency failures. When a dependency cannot be found, the strongest signal is a synthesized `${Package}_NOT_FOUND_MESSAGE` explaining which transitive dependency failed, followed by early return from the package config file.
