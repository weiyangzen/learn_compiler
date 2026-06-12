# Research: sources/cmake/Modules/Linker/GNU.cmake

## Purpose
Defines shared linker capability variables and warning-as-error behavior for a linker family used by multiple languages.

## Important APIs/Data Structures
Defined entry points: function `__linker_gnu`. Key variables/properties: `CMAKE_${lang}_LINKER_DEPFILE_FLAGS`, `CMAKE_${lang}_LINKER_DEPFILE_FORMAT`, `CMAKE_${lang}_LINKER_DEPFILE_SUPPORTED`, `CMAKE_${lang}_LINK_DEPENDS_USE_LINKER`, `CMAKE_${lang}_LINK_OPTIONS_WARNING_AS_ERROR`.

## Control Flow
Execution is branch-heavy and gates behavior on platform, compiler family, generator, or cache variables. It shells out to host tools to inspect toolchain capabilities, SDK paths, NDK metadata, or external test runners.

## Dependencies
External/runtime dependencies: `gcc`.

## Integration Points
Its outputs populate `CMAKE_<LANG>_*` linker capability variables that generator backends and link rule templates consume.

## Risks
Behavior depends on host tool availability and output formats, so vendor or version changes can silently break detection logic. Parsing is regex-driven, which makes the module sensitive to small format changes in external files, compiler diagnostics, or metadata stubs.

## Test/Build Signals
Relies on external command exit codes and parsed stdout/stderr during configuration. Most validation is indirect: later compiler/link steps, find logic, or generated link commands reveal whether the configured variables are correct.
