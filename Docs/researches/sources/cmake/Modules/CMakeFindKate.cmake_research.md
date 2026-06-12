# Research: sources/cmake/Modules/CMakeFindKate.cmake

## Purpose
This helper prepares default build arguments and file-mode settings for the Kate extra generator. It is generator support code used to make Kate project files invoke builds sensibly.

## Important APIs/data structures
The main cache variables are `CMAKE_KATE_MAKE_ARGUMENTS` and `CMAKE_KATE_FILES_MODE`. Temporary state includes `_CMAKE_KATE_PROCESSOR_COUNT` and `_CMAKE_KATE_INITIAL_MAKE_ARGS`.

## Control flow
The module counts host processors, and when the host is Unix and the selected build tool name contains `make`, it seeds the initial make arguments with `-jN`. It then writes `CMAKE_KATE_MAKE_ARGUMENTS` as a cache string and creates `CMAKE_KATE_FILES_MODE` with allowed values `AUTO`, `SVN`, `GIT`, and `LIST`.

## Dependencies
It depends on `ProcessorCount`, the host/platform variables used by the heuristic, and the already selected `CMAKE_MAKE_PROGRAM`. No external IDE executable lookup is performed here.

## Integration points
The Kate extra generator reads these cache entries when writing project files so build invocations can use parallel make and file listing can honor version-control or explicit-list modes. The variables are user-tunable cache knobs rather than hard-coded generator constants.

## Risks
The parallel-build heuristic is intentionally simplistic and only recognizes Unix plus a tool name containing `make`, so it may miss faster configurations or apply an inappropriate default for wrapper tools. The file-mode setting is also only a hint surface; incorrect forced values can lead to incomplete or noisy project file contents.

## Test/build signals
Successful configuration leaves the two Kate cache variables available, often with `-jN` preselected. Problems generally appear later in IDE behavior, such as nonparallel builds or incorrect source file listings.
