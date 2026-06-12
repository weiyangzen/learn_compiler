# Research: sources/cmake/Tests/UseSWIG/LegacyConfiguration.cmake

## Purpose
This file is a CMake configuration fragment for SWIG integration coverage. It contributes one part of the test matrix by declaring a project, helper macro, or validation step.

## Important APIs/Data Structures
- Core CMake commands: `cmake_diagnostic`, `find_package`, `include`, `if`, `set`, `else`, `endif`, `unset`, `include_directories`, `separate_arguments`.
- Key variables/properties: `PS`, `SWIG_LANG_LIBRARIES`, `SWIG_LANG_TYPE`, `SET`, `CMD_DEPRECATED`, `IGNORE`, `SWIG`, `REQUIRED`.
- Referenced sibling fixtures: `example.cxx`.

## Control Flow
Execution is top-down: it starts with `cmake_diagnostic()`, then `find_package()`, then continues through `include()`, `if()`, `set()`, `else()`. The main branching points are 8 `if()` blocks.

## Dependencies
- Included CMake modules/fragments: `${SWIG_USE_FILE}`.
- External packages/languages requested: `SWIG`, `PythonInterp`, `PythonLibs`, `Perl`, `PerlLibs`, `TCL`.
- Local file dependencies visible from the same subset: `example.cxx`, `BasicConfiguration.cmake`, `CMakeLists.txt`, `example.h`, `runme.pl`, `runme.py`.

## Integration Points
- The file integrates through the sibling `CMakeLists.txt` or `.cmake` harness that builds or validates it as part of the test suite.
- Closest same-subset handoff points: `BasicConfiguration.cmake`, `CMakeLists.txt`, `example.cxx`, `example.h`, `runme.pl`, `runme.py`.
- At the suite level, it contributes to SWIG integration coverage.

## Risks
- Most scripts are intentionally narrow but still depend on policy defaults, compiler availability, generator semantics, and command-line diagnostics that can drift across platforms.
- The scenario is also gated by optional toolchains or platform SDKs, so portability is lower than for plain C/C++ tests.

## Test/Build Signals
- The relevant signal is whether CMake accepts the script and whether parent harness logic observes the expected side effects.
