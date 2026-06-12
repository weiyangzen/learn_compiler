# Research: sources/cmake/Tests/RunCMake/CMP0104/CMP0104-Common.cmake

## Purpose
This helper script factors shared setup for a family of policy or dependency tests so multiple cases can reuse the same assertions with different policy modes.

## Important APIs/Data Structures
Primary commands: `enable_language()`, `add_library()` Named artifacts: `cxx main.c`, `cuda main.c`

## Control Flow
Control flow is linear: CMake evaluates the statements in order and records the resulting test fixture or target graph.

## Dependencies
Dependencies visible in the file include `cxx main.c`, `cuda main.c`.

## Integration Points
Within the allowed subset, it is referenced by `CMP0104-NEW.cmake`, `CMP0104-OFF.cmake`, `CMP0104-OLD.cmake`, `CMP0104-WARN.cmake`.

## Risks
Key risks are that policy-oriented expectations can become stale when defaults or diagnostics change upstream.

## Test/Build Signals
Test/build signals come from `enable_language()`, `add_library()`, which either configure the case or trigger the build step whose outputs are checked by sibling fixtures.
