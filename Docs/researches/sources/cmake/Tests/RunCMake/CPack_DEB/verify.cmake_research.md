# Research: sources/cmake/Tests/RunCMake/CPack_DEB/verify.cmake

File profile: CMake script; 6 lines / 256 characters.
Suite context: `CPack_DEB`. RunCMake coverage for Debian package generation and post-package verification.

## Purpose
This script is a shared post-run validator. It loads generated files or command results and asserts that key variables or outputs match the scenario's contract.

## Important APIs/Data Structures
Key commands: `execute_process()`, `message()`. Representative data values: `dpkg-deb --info`, `dpkg-deb --contents`, `ar t`.

## Control Flow
The script is mostly linear: set variables, register expectations, and let the harness consume them.

## Dependencies
The main dependency is the surrounding `CPack_DEB` RunCMake harness and the generated files it points this script at.

## Integration Points
It integrates through the `CPack_DEB` test harness, which references this file by path and treats its contents as part of the expected scenario contract.

## Risks
The main risk is fixture drift: these files encode narrow expectations that must evolve alongside the tested generator behavior.

## Test/Build Signals
Build/test signals come from successful configure or script execution around `execute_process()`, `message()`, plus any explicit `message(FATAL_ERROR)` or verifier failures.
