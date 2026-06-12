# Research: sources/cmake/Tests/RunCMake/CMP0081/CMP0081-Common.cmake

## Purpose
This helper script factors shared setup for a family of policy or dependency tests so multiple cases can reuse the same assertions with different policy modes.

## Important APIs/Data Structures
Primary commands: `enable_language()`, `add_library()`, `set_target_properties()` Named artifacts: `foo SHARED empty.c`

## Control Flow
Control flow is linear: CMake evaluates the statements in order and records the resulting test fixture or target graph.

## Dependencies
Dependencies visible in the file include `foo SHARED empty.c`.

## Integration Points
Within the allowed subset, it is referenced by `CMP0081-NEW.cmake`, `CMP0081-OLD.cmake`, `CMP0081-WARN.cmake`.

## Risks
Key risks are that policy-oriented expectations can become stale when defaults or diagnostics change upstream.

## Test/Build Signals
Test/build signals come from `enable_language()`, `add_library()`, which either configure the case or trigger the build step whose outputs are checked by sibling fixtures.
