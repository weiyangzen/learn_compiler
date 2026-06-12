# Research: sources/cmake/Tests/RunCMake/CPack/tests/GENERATE_SHLIBS_LDCONFIG/VerifyResult.cmake

File profile: CMake script; 37 lines / 1192 characters.
Suite context: `CPack`. RunCMake coverage for CPack package generators, per-generator metadata, and archive verification helpers.

## Purpose
This helper validates generated output after the main scenario runs. It usually inspects package metadata, command output, or extracted files and turns mismatches into hard test failures.

## Important APIs/Data Structures
Key commands: `execute_process()`, `find_program()`, `set()`. Representative data values: `${DPKG_EXECUTABLE}`, `Debian 'dpkg' package management program version ([0-9]+\.[0-9]+\.[0-9]+).*`, `${_dpkg_version_re}`, `${CMAKE_MATCH_1}`, `^libtest_lib 0\\.8 generate_shlibs_ldconfig \\(>\\= 0\\.1\\.1\\)\n$`, `-rw-r--r--`.

## Control Flow
Control flow branches on generator, packaging mode, platform, or policy variables through `if()` blocks. Verification helpers are called after generation to inspect package metadata or output files.

## Dependencies
Debian-oriented helpers are required for control-file inspection.

## Integration Points
It integrates after package creation or command execution, reading files selected by the harness and converting content mismatches into test failures.

## Risks
Verification logic can become too strict about formatting details and fail on benign upstream output changes.

## Test/Build Signals
Build/test signals come from successful configure or script execution around `execute_process()`, `find_program()`, `set()`, plus any explicit `message(FATAL_ERROR)` or verifier failures.
