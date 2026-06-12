# Research: sources/cmake/Modules/UseJava/Symlinks.cmake

## Purpose
Helper script for creating or updating versionless jar symlinks alongside versioned jar outputs on UNIX platforms.

## Important APIs/Data Structures
- Inputs: `_JAVA_TARGET_OUTPUT_LINK`, `_JAVA_TARGET_OUTPUT_NAME`, `_JAVA_TARGET_DIR`.
- Discovers `ln` via `find_program(LN_EXECUTABLE NAMES ln)`.
- Executes `ln -sf`.

## Control Flow
- Runs only on `UNIX` and only if a link name is requested.
- Validates the target output name, finds `ln`, and runs a force-update symbolic link command in the output directory.
- Missing output name triggers `SEND_ERROR`.

## Dependencies
- Requires a UNIX-like host and the `ln` program.
- Invoked from `UseJava.cmake` through `cmake -P`.

## Integration Points
- Used both for creating a relative link in the jar output directory and, for JNI targets, another link path variant.

## Risks
- No explicit error handling is performed on `_result_symlink_creation`.
- Non-UNIX hosts silently skip link creation, so downstream assumptions about alias files can be wrong.

## Test/Build Signals
- Successful execution leaves a symlink named `_JAVA_TARGET_OUTPUT_LINK` in `_JAVA_TARGET_DIR`.
