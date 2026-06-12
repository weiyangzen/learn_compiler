# Research: sources/cmake/Tests/RunCMake/DependencyGraph/neverbuild.c

## Purpose
Implements a tiny fixture source used to create predictable target/link behavior inside the test suite. RunCMake suite validating dependency-graph pruning, optimization toggles, and runtime target materialization. Representative cases: ${name}, ${name}-build, Property.

## Important APIs/Data Structures
- The file exposes only trivial fixture-level symbols.

## Control Flow
The file is declarative or too small to contain meaningful branching; its role is structural within the build graph.

## Dependencies
- Referenced from sibling suite files such as `sources/cmake/Tests/RunCMake/DependencyGraph/RuntimeTargets.cmake`.
- Build participation is defined by CMake fixture scripts in `sources/cmake/Tests/RunCMake/DependencyGraph` rather than by the source file alone.

## Integration Points
- Integrated into the `DependencyGraph` scenario as a fixture compilation unit, with target wiring declared by sibling CMake scripts.

## Risks
- Fixture sources are intentionally tiny, so they validate toolchain wiring better than they validate realistic program behavior.

## Test/Build Signals
- Placement under `Tests/RunCMake` marks the file as a compile/link fixture for automated regression scenarios.
