# Research: sources/cmake/Modules/Internal/CMakeDetermineLinkerId.cmake

## Purpose
This function identifies the linker used by a language compiler, recording the linker vendor, version, and frontend variant for downstream platform/linker module selection.

## Important APIs/Data Structures
- Entry point: `cmake_determine_linker_id(lang linker)`.
- Outputs: `CMAKE_<lang>_COMPILER_LINKER_ID`, `_VERSION`, `_FRONTEND_VARIANT`.
- Probe flags: `-v`, `-V`, `--version`.
- Recognized linker IDs include AppleClang, WILD, MOLD, LLD, GNU, GNUgold, MSVC, OpenWatcom, Solaris, and AIX.

## Control Flow
If no linker path is given, the function clears all linker-ID outputs and returns. Otherwise it iterates a small set of version/help flags, runs the linker, logs the first paragraph of output to the configure log, and matches the output against a sequence of regexes. On the first match it records the linker ID, version, and an inferred frontend family such as `GNU` or `MSVC`, then exports those values to the parent scope.

## Dependencies
- Requires a callable linker executable and the effective/system name variables for some platform-specific matches.
- Uses `execute_process` and regex parsing of human-readable version text.

## Integration Points
- Upstream of every language-specific linker-information module that keys off `CMAKE_<lang>_COMPILER_LINKER_ID`.
- The frontend variant influences later command-line formatting and linker feature handling.

## Risks
- Detection depends on version-string formats that external linkers may change.
- The code intentionally ignores non-zero exit codes for unsupported flags, so subtle failures can still look like “unknown linker” rather than hard errors.

## Test/Build Signals
- Success populates the linker ID/version variables in the parent scope.
- Configure logs record the raw linker invocation/output used for matching, which is the main debugging signal when detection fails.
