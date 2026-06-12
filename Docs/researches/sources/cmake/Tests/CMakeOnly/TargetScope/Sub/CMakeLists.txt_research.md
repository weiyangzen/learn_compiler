# Research: sources/cmake/Tests/CMakeOnly/TargetScope/Sub/CMakeLists.txt

## Purpose
This `CMakeLists.txt` defines a small build graph used as a regression fixture. The file exists to exercise specific CMake behavior with minimal targets and explicit checks.

## Important APIs/Data Structures
Build graph nodes introduced here: `SubLibLocal`, `SubLibGlobal`. Primary CMake commands exercised: `add_library`, `add_subdirectory`, `if`, `message`, `endif`.

## Control Flow
The script is driven by if=2. The flow is configure-time only: set state, optionally branch on platform or configuration variables, and emit an error when expectations are violated.

## Dependencies
Direct dependencies include `Sub`.

## Integration Points
It integrates with the build graph through lightweight fixture targets whose names become link, install, or packaging inputs elsewhere.

## Risks
The file encodes pass/fail behavior through explicit `message(FATAL_ERROR|SEND_ERROR)` checks, so even small wording or control-flow changes can flip the test outcome. Pattern-based assertions can fail if error text or path normalization changes across platforms.

## Test/Build Signals
Pass/fail is communicated through explicit CMake diagnostics.
