# Research: sources/ccache/misc/cppcheck-suppressions.txt

## Purpose
This file configures project-specific Cppcheck suppressions, mainly to ignore third-party code and one low-value warning category.

## Important APIs/Data Structures
- A glob suppression for `*/third_party/*`.
- A rule suppressing `noExplicitConstructor`.

## Control Flow
The file is declarative. Cppcheck reads it and filters diagnostics according to the listed suppressions.

## Dependencies
It depends on Cppcheck’s suppression-file format and is referenced by `cmake/CodeAnalysis.cmake`.

## Integration Points
- Injected into `CMAKE_CXX_CPPCHECK` when static analysis is enabled.
- Keeps first-party signal quality higher by excluding vendored code.

## Risks
Suppression drift can hide issues that later become relevant. The file is short, so any new false-positive patterns would need explicit maintenance.

## Test/Build Signals
The main signal is cleaner Cppcheck output during analysis-enabled builds.
