# Research: sources/cmake/Modules/FindCVS.cmake

## Purpose
`FindCVS.cmake` locates a command-line CVS client, mainly for older build logic that wants to invoke CVS tools from CMake.

## Important APIs/data structures
- Result variables: `CVS_FOUND`.
- Cache variable: `CVS_EXECUTABLE`.
- Windows registry probes: `CVSNT_TypeLib_Win32`, `CVSNT_Services_EventMessagePath`, `WinCVS_Folder_Command`, `TortoiseCVS_*`.

## Control flow
The module derives several candidate directories from Windows registry keys associated with CVSNT, WinCVS, and TortoiseCVS, then runs `find_program(CVS_EXECUTABLE cvs ...)`. It marks the executable advanced and validates presence with `find_package_handle_standard_args(CVS DEFAULT_MSG CVS_EXECUTABLE)`.

## Dependencies
- `FindPackageHandleStandardArgs`
- Windows registry-backed `get_filename_component()` lookups when running on Windows

## Integration points
- Intended for `find_package(CVS)` followed by `execute_process(COMMAND ${CVS_EXECUTABLE} ...)`.
- Mostly useful in older source-control-aware scripts rather than modern project builds.

## Risks
- Registry-based discovery is legacy Windows-specific logic and may not reflect current install layouts.
- The module only finds the executable; it does not validate repository access, server setup, or client behavior.

## Test/build signals
- `CVS_FOUND` and a resolved `CVS_EXECUTABLE` are the only success criteria.
- A quick downstream `execute_process(COMMAND ${CVS_EXECUTABLE} --help)` is the natural runtime validation signal.
