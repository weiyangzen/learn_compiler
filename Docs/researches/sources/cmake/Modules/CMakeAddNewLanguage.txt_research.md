# Research: sources/cmake/Modules/CMakeAddNewLanguage.txt

## Purpose
This text file is developer-facing guidance for adding a new language frontend to CMake. It describes the minimum internal module set needed for compiler detection, compiler information caching, build rule setup, and compiler testing.

## Important APIs/Data Structures
- Identifies the expected module family:
  - `CMakeDetermine(LANG)Compiler.cmake`
  - `CMake(LANG)Compiler.cmake.in`
  - `CMake(LANG)Information.cmake`
  - `CMakeTest(LANG)Compiler.cmake`
  - optional `CMake(LANG)LinkerInformation.cmake`
- Documents canonical variables such as `CMAKE_(LANG)_CREATE_SHARED_LIBRARY`, `CMAKE_(LANG)_COMPILE_OBJECT`, and `CMAKE_(LANG)_USE_LINKER_INFORMATION`.

## Control Flow
- There is no executable logic.
- The document outlines the lifecycle behind `project()`/`enable_language()`: determine compiler, cache compiler facts, define language rules, and test compiler usability.

## Dependencies
- Conceptually depends on CMake's internal language-enablement pipeline.
- No runtime module imports.

## Integration Points
- Serves CMake maintainers and external language-support authors placing analogous modules on `CMAKE_MODULE_PATH`.
- Explicitly states that this surface is an internal API with no compatibility guarantees.

## Risks
- The document warns that external language support built on these hooks must be ported release by release.
- Because it documents internal APIs, consumers can easily overestimate compatibility if they treat it as a stable extension point.

## Test/Build Signals
- No direct tests.
- The implied validation path is successful `project()/enable_language()` execution for the new language plus a passing `CMakeTest(LANG)Compiler.cmake`.
