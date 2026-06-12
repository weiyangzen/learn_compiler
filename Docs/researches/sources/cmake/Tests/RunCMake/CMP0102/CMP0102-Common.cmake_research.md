# Research: sources/cmake/Tests/RunCMake/CMP0102/CMP0102-Common.cmake

## Purpose
This helper script factors shared setup for a family of policy or dependency tests so multiple cases can reuse the same assertions with different policy modes.

## Important APIs/Data Structures
Primary commands: `mark_as_advanced()`

## Control Flow
Control flow is linear: CMake evaluates the statements in order and records the resulting test fixture or target graph.

## Dependencies
The file has no rich internal dependency list; it is mainly consumed directly by its neighboring test harness files.

## Integration Points
Within the allowed subset, it is referenced by `CMP0102-NEW.cmake`, `CMP0102-OLD.cmake`, `CMP0102-WARN-Default.cmake`, `CMP0102-WARN.cmake`.

## Risks
Key risks are that policy-oriented expectations can become stale when defaults or diagnostics change upstream.

## Test/Build Signals
The signal is mostly indirect: successful configuration or the downstream build outcome tells the harness whether this script behaved as intended.
