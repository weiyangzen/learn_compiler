# Research: sources/cmake/Tests/RunCMake/FindBoost/CMakePackageFixtures/boost_system-1.70.0/boost_system-config.cmake

## Purpose
This CMake package fixture emulates an installed package configuration file used by `FindBoost` config-mode tests. Its role is to expose imported targets, version metadata, or build-variant selection logic without depending on a real Boost installation.

## Important APIs/Data Structures
Helper definitions: `_BOOST_SKIPPED`. Targets or imported targets mentioned: `Boost::system`. Important CMake commands: `if`, `message`, `add_library`, `set_target_properties`, `include`, `file`, `foreach`, `find_package`.

## Control Flow
The script is procedural CMake: it sets variables, then performs package discovery, include chaining, target or test creation, iteration over variants or cases, conditional branching. User-defined helpers such as `_BOOST_SKIPPED` encapsulate repeated checks or setup. It contains early-return paths that stop processing once a target already exists or a required variant/dependency is missing. Variant selection is data-driven where the file glob expands sibling fixtures and each candidate is included in turn.

## Dependencies
The file depends on `${CMAKE_CURRENT_LIST_DIR}/../BoostDetectToolset-1.70.0.cmake`, `${f}`, `boost_${dep_boost_system} 1.70.0 EXACT CONFIG ${_BOOST_REQUIRED} ${_BOOST_QUIET} HINTS ${_BOOST_CMAKEDIR}`. Relative-path sensitivity is important because many fixtures are located by name or by their installed-package layout rather than through a flexible search abstraction.

## Integration Points
This file integrates with `FindBoost` module-mode and config-mode tests; the generic `RunCMake` test driver; peer files in the same scenario directory.

## Risks
Key risks: glob-based variant discovery is order-sensitive if new sibling fixtures are added; behavior is sensitive to cache, environment, or generator state; version and policy assertions can become stale when upstream CMake behavior changes.

## Test/Build Signals
Test and build signals: primary signal is whether package discovery succeeds and which variables/targets are set.
