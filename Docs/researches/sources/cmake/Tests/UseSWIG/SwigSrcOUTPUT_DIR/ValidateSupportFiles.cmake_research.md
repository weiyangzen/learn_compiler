# Research: sources/cmake/Tests/UseSWIG/SwigSrcOUTPUT_DIR/ValidateSupportFiles.cmake

## Purpose
This file is a CMake configuration fragment for SWIG integration coverage. It contributes one part of the test matrix by declaring a project, helper macro, or validation step.

## Important APIs/Data Structures
- Core CMake commands: `foreach`, `file`, `list`, `endforeach`, `if`, `set`, `else`, `endif`, `message`.
- Key variables/properties: `expected_files`, `IN`, `LISTS`, `SUPPORT_FILES_DIRECTORY`, `GLOB_RECURSE`, `LIST_DIRECTORIES`, `TRUE`, `RELATIVE`.
- The main data structure is the ordered argument list passed into the invoked commands; this matters for generator expressions, result variables, and policy toggles.

## Control Flow
Execution is top-down: it starts with `foreach()`, then `file()`, then continues through `list()`, `endforeach()`, `list()`, `if()`. The main branching points are 2 `if()` blocks, 1 `foreach()` block.

## Dependencies
- Local file dependencies visible from the same subset: `CMakeLists.txt`, `bar.hpp`, `cs.cpp`, `foo.hpp`.

## Integration Points
- The file integrates through the sibling `CMakeLists.txt` or `.cmake` harness that builds or validates it as part of the test suite.
- Closest same-subset handoff points: `CMakeLists.txt`, `bar.hpp`, `cs.cpp`, `foo.hpp`.
- At the suite level, it contributes to SWIG integration coverage.

## Risks
- Most scripts are intentionally narrow but still depend on policy defaults, compiler availability, generator semantics, and command-line diagnostics that can drift across platforms.
- The scenario is also gated by optional toolchains or platform SDKs, so portability is lower than for plain C/C++ tests.

## Test/Build Signals
- The relevant signal is whether CMake accepts the script and whether parent harness logic observes the expected side effects.
