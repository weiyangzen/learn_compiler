# Research: sources/cmake/Tests/ExternalProject/gitrepo.bash

## Purpose
Provides an auxiliary shell workflow for the surrounding test, typically to create or mutate external-project inputs before CMake drives the scenario.

## Important APIs/Data Structures
- string literal `$(mktemp -d)`
- string literal `rm -rf '$tmpdir'`
- string literal `${BASH_SOURCE%/*}`
- string literal `$tmpdir/.gitconfig`

## Control Flow
Shell execution is branch-heavy, driven by command sequencing to prepare the external-project test state.

## Dependencies
- sibling artifact `CMakeLists.txt`

## Integration Points
- Referenced by `sources/cmake/Tests/ExternalProject/CMakeLists.txt`
- Consumed from `sources/cmake/Tests/ExternalProject/CMakeLists.txt`
- Touches sibling `sources/cmake/Tests/ExternalProject/CMakeLists.txt`
- Touches sibling `sources/cmake/Tests/ExternalProject/Example/CMakeLists.txt`

## Risks
- Primary risk is semantic drift between what the script declares and what the regression test expects CMake to generate.

## Test/Build Signals
- Build feedback is mostly structural: the file exists so the surrounding test can assert that generation, discovery, or dependency scanning behaves as expected.
