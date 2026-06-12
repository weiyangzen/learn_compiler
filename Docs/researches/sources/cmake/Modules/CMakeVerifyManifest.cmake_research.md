# Research: sources/cmake/Modules/CMakeVerifyManifest.cmake

## Purpose
- Implements a script-mode verification pass that checks whether embedded or side-by-side CRT manifest versions used by built binaries are covered by shipped `.manifest` files.

## Important APIs/Data Structures
- `crt_version(file list_var)` extracts `Microsoft.VC...CRT` version strings from a manifest, executable, or DLL and appends unique versions to the target list variable.
- `check_version(file manifest_versions)` compares versions found in a binary against discovered and user-allowed versions, setting the parent-scope `fatal_error` flag when mismatches appear.
- Top-level lists include `manifest_version_list`, `manifest_files`, `exe_files`, and `dll_files`.

## Control Flow
- The script first recursively globs `*.manifest` files, extracts all CRT versions, and fatally errors if none are found.
- It then globs `*.exe` and `*.dll`, extracts embedded manifest versions from each, and checks whether every version belongs to the shipped manifest set or the optional `allow_versions` override.
- At the end, any mismatch recorded via `fatal_error` becomes a final `message(FATAL_ERROR ...)` so `cmake -P` exits non-zero.

## Dependencies
- Depends on script-mode execution, `file(GLOB_RECURSE)`, `file(STRINGS)`, and policy `CMP0159` for regex match-variable behavior.

## Integration Points
- Intended to be included from a project-local script run with `cmake -P`, typically in packaging or release-validation workflows.

## Risks
- Recursive globbing makes the result sensitive to the current source directory and file layout.
- The regex is targeted specifically at Microsoft CRT assembly identifiers and does not generalize to arbitrary manifest schemas.

## Test/Build Signals
- Positive signals are informational messages listing discovered versions and a zero exit code from script mode.
- Negative signals are explicit `ERROR:` messages per binary mismatch followed by a fatal summary error.
