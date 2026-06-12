# Research: sources/cmake/Modules/FindHTMLHelp.cmake

## Purpose
`FindHTMLHelp.cmake` looks for the legacy Microsoft HTML Help Workshop toolchain: the compiler `hhc.exe`, the `htmlhelp.h` header, and the `htmlhelp.lib` import library needed for API consumers.

## Important APIs/Data Structures
It exports `HTMLHelp_FOUND`, `HTML_HELP_COMPILER`, `HTML_HELP_INCLUDE_PATH`, and `HTML_HELP_LIBRARY`. There are no imported targets, helper functions, or version variables.

## Control Flow
All logic is gated on `WIN32`. On Windows, the module probes registry-based install roots, derives the compiler directory, then searches adjacent `include` and `lib` subdirectories for the header and library. It marks cache variables advanced and sets `HTMLHelp_FOUND` to true only when all three artifacts are present; otherwise it sets it false.

## Dependencies
Dependencies are Windows registry access, `find_program`, `find_path`, and `find_library`. The module does not use `find_package_handle_standard_args`.

## Integration Points
Projects use `find_package(HTMLHelp)` when generating `.chm` help files or linking against the HTML Help API from Windows code.

## Risks
The module is tied to a deprecated Microsoft toolchain and assumes a very specific installation layout. It also uses a stricter "all three artifacts required" policy, which may be too rigid for projects that only need the compiler or only need the API library.

## Test/Build Signals
Success means all three Windows artifacts were discovered. Failure is expected on non-Windows systems and on modern Windows machines without HTML Help Workshop installed.
