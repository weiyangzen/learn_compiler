# Research: sources/cmake/Tests/RunCMake/CMP0111/CMP0111-Common.cmake

## Purpose
This helper script factors shared setup for a family of policy or dependency tests so multiple cases can reuse the same assertions with different policy modes.

## Important APIs/Data Structures
Primary commands: `add_library()`, `target_link_libraries()` Named artifacts: `module MODULE module.c`

## Control Flow
Control flow is linear: CMake evaluates the statements in order and records the resulting test fixture or target graph.

## Dependencies
Dependencies visible in the file include `module MODULE module.c`.

## Integration Points
Within the allowed subset, it is referenced by `CMP0111-NEW.cmake`, `CMP0111-OLD.cmake`, `CMP0111-WARN.cmake`.

## Risks
Key risks are that policy-oriented expectations can become stale when defaults or diagnostics change upstream.

## Test/Build Signals
Test/build signals come from `add_library()`, which either configure the case or trigger the build step whose outputs are checked by sibling fixtures.
