# Research: sources/cmake/Tests/RunCMake/CMP0116/Common.cmake

## Purpose
This helper script factors shared setup for a family of policy or dependency tests so multiple cases can reuse the same assertions with different policy modes.

## Important APIs/Data Structures
Primary commands: `add_custom_command()`, `add_custom_target()`, `add_subdirectory()` Named artifacts: `  OUTPUT top.txt`, `top.txt`, `topdep.txt`, `topstamp.txt`, `/WriteDepfile.cmake`, `  DEPFILE top.txt`

## Control Flow
The active steps are mostly side effects from `add_custom_command()`, `add_custom_target()`, so control flow is declarative and build-system oriented rather than algorithmic.

## Dependencies
Dependencies visible in the file include `add_subdirectory(Subdirectory)`, `OUTPUT top.txt`, `top.txt`, `topdep.txt`, `topstamp.txt`, `/WriteDepfile.cmake`, `DEPFILE top.txt`, the `cmake` executable invoked through `CMAKE_COMMAND`.

## Integration Points
Within the allowed subset, it is referenced by `CMP0060-NEW.cmake`, `CMP0081-NEW.cmake`, `CMP0081-OLD.cmake`, `CMP0081-WARN.cmake`, `CMP0102-NEW.cmake`.

## Risks
Key risks are that policy-oriented expectations can become stale when defaults or diagnostics change upstream; dependency-scanner behavior is toolchain-dependent, so small compiler or linker changes can invalidate expectations.

## Test/Build Signals
Test/build signals come from `add_custom_command()`, `add_custom_target()`, which either configure the case or trigger the build step whose outputs are checked by sibling fixtures.
