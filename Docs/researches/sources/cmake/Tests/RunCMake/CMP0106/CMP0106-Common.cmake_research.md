# Research: sources/cmake/Tests/RunCMake/CMP0106/CMP0106-Common.cmake

## Purpose
This helper script factors shared setup for a family of policy or dependency tests so multiple cases can reuse the same assertions with different policy modes.

## Important APIs/Data Structures
Primary commands: `include()`, `if()`, `message()`, `endif()` Named artifacts: `/Modules/Documentation.cmake`

## Control Flow
Branching is driven by CMake conditionals like `if`, which gate generator-, platform-, or policy-specific behavior.

## Dependencies
Dependencies visible in the file include `include(Documentation OPTIONAL RESULT_VARIABLE found)`, `include(${CMAKE_ROOT}/Modules/Documentation.cmake)`, `/Modules/Documentation.cmake`.

## Integration Points
Within the allowed subset, it is referenced by `CMP0106-NEW.cmake`, `CMP0106-OLD.cmake`, `CMP0106-WARN-VTK.cmake`, `CMP0106-WARN.cmake`.

## Risks
Key risks are that policy-oriented expectations can become stale when defaults or diagnostics change upstream.

## Test/Build Signals
The signal is mostly indirect: successful configuration or the downstream build outcome tells the harness whether this script behaved as intended.
