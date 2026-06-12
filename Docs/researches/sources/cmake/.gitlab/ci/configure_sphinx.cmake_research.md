# Research: sources/cmake/.gitlab/ci/configure_sphinx.cmake

## Purpose
CTest/CMake cache seed for the `sphinx` CI configuration; turns feature probes, compilers, generators, packaging, or sanitizer behavior on and off before the configure stage.

## Important APIs/Data Structures
- Key cache/config variables: SPHINX_INFO, SPHINX_MAN, SPHINX_HTML, SPHINX_SINGLEHTML, SPHINX_QTHELP, SPHINX_TEXT, SPHINX_LINKCHECK

## Control Flow
- Main branching/iteration points: if(NOT "$ENV{CMAKE_CI_NIGHTLY}" STREQUAL "")
- Flow is mostly declarative: values are set during parse time and later consumed by the configure, build, test, or install stages.

## Dependencies
- External/runtime dependencies mentioned in the file: CMake, Qt

## Integration Points
- Referenced by these in-scope files: sources/cmake/.gitlab/ci/configure_fedora44_sphinx.cmake, sources/cmake/.gitlab/ci/configure_fedora44_sphinx_package.cmake
- Selected indirectly through `CMAKE_CONFIGURATION`; `ctest_configure.cmake` or `ctest_standalone.cmake` passes it to CMake with `-C configure_<name>.cmake`.

## Risks
- Behavior changes between branch, merge request, nightly, or scheduled contexts, which makes mis-scoped variables a common source of surprise.

## Test/Build Signals
- Signal is mainly indirect: later configure/build/test jobs fail if this file provides bad inputs.

