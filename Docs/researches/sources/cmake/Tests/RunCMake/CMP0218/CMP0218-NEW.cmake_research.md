# Research: sources/cmake/Tests/RunCMake/CMP0218/CMP0218-NEW.cmake

## Purpose
This CMake script is a focused regression case for policy `CMP0218`. It sets up only the commands needed to exercise that policy branch and relies on the RunCMake harness to assert the resulting status and diagnostics.

## Important APIs/Data Structures
Key commands: `cmake_policy`, `function`, `if`, `message`, `endif`, `endfunction`, `cmake_diagnostic`, `block`, `set`, `endblock`, `expect`. Important variables/properties: `CMP0218`, `CMAKE_WARN_DEPRECATED`, `CMAKE_ERROR_DEPRECATED`, `CMD_DEPRECATED`. Defined helpers: `expect`.

## Control Flow
The file defines helper routines before invoking them, so evaluation is split between declaration time and later top-level calls. Conditional branches gate behavior on policy, platform, or environment assumptions, allowing the same file to validate multiple execution paths. `block()` scopes isolate temporary variable changes so the script can assert local side effects without leaking them to later checks.

## Dependencies
This file depends on the surrounding RunCMake directory setup and default CMake built-in commands.

## Integration Points
The file integrates with sibling fixtures and the directory `RunCMakeTest.cmake` driver rather than with production build logic.

## Risks
The test is tightly coupled to the current semantics of the named policy, so upstream policy churn can invalidate the report quickly.

## Test/Build Signals
The file emits direct configure-time signals through CMake messages or property/diagnostic checks, so success depends on those checks remaining aligned with the current CMake implementation.
