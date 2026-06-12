# Research: sources/cmake/Tests/RunCMake/CMP0060/CMP0060-Common.cmake

## Purpose
This helper script factors shared setup for a family of policy or dependency tests so multiple cases can reuse the same assertions with different policy modes.

## Important APIs/Data Structures
Primary commands: `get_property()`, `if()`, `set()`, `endif()`, `list()`, `add_library()`, `set_property()`, `add_executable()` Named artifacts: ` generators we depend on RunCMakeTest.cmake`, `CMP0060 STATIC cmp0060.c`, `main1 main.c`, `main2 main.c`

## Control Flow
Branching is driven by CMake conditionals like `if`, which gate generator-, platform-, or policy-specific behavior.

## Dependencies
Dependencies visible in the file include `generators we depend on RunCMakeTest.cmake`, `CMP0060 STATIC cmp0060.c`, `main1 main.c`, `main2 main.c`, the external `RunCMake` test harness module.

## Integration Points
Within the allowed subset, it is referenced by `CMP0060-NEW.cmake`.

## Risks
Key risks are that generator-specific branches can diverge as backends evolve; policy-oriented expectations can become stale when defaults or diagnostics change upstream.

## Test/Build Signals
Test/build signals come from `add_library()`, `add_executable()`, which either configure the case or trigger the build step whose outputs are checked by sibling fixtures.
