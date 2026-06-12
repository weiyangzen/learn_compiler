# Research: sources/cmake/Modules/CMakeGraphVizOptions.cmake

## Purpose
This module is now a documentation-only placeholder indicating that Graphviz support is handled through the `cmake --graphviz` option rather than through an includable project module. It exists to preserve the historical file path without carrying active logic.

## Important APIs/data structures
There are no macros, functions, or variables defined here. The file only contains an `.rst` note describing its obsolete role.

## Control flow
No executable CMake code runs when the file is included. It has no side effects.

## Dependencies
The module has no runtime dependencies. Its only connection is conceptual: users should refer to the command-line Graphviz option instead.

## Integration points
Compatibility is the only integration point; code that still includes the file does not crash, but it also gains no functionality. Real Graphviz generation lives in CMake's command-line handling, not in project logic here.

## Risks
The filename can mislead maintainers into expecting configurable Graphviz variables in-project when none exist. Old project code that relies on side effects from this include will silently do nothing.

## Test/build signals
There are no direct signals because nothing executes. Success is simply that inclusion is harmless.
