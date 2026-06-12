# Research: sources/cmake/Tests/RunCMake/CPack/tests/EXTRA/VerifyResult.cmake

File profile: CMake script; 18 lines / 738 characters.
Suite context: `CPack`. RunCMake coverage for CPack package generators, per-generator metadata, and archive verification helpers.

## Purpose
This helper validates generated output after the main scenario runs. It usually inspects package metadata, command output, or extracted files and turns mismatches into hard test failures.

## Important APIs/Data Structures
Key commands: `set()`. Representative data values: `^echo default_preinst$`, `-rwxr-xr-x`, `^echo default_prerm$`, `${FOUND_FILE_1}`, `foo`, `preinst;prerm`.

## Control Flow
Verification helpers are called after generation to inspect package metadata or output files.

## Dependencies
Debian-oriented helpers are required for control-file inspection.

## Integration Points
It integrates after package creation or command execution, reading files selected by the harness and converting content mismatches into test failures.

## Risks
Verification logic can become too strict about formatting details and fail on benign upstream output changes.

## Test/Build Signals
Build/test signals come from successful configure or script execution around `set()`, plus any explicit `message(FATAL_ERROR)` or verifier failures.
