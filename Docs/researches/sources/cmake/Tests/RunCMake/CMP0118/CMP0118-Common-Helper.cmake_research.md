# Research: sources/cmake/Tests/RunCMake/CMP0118/CMP0118-Common-Helper.cmake

## Purpose
This helper script factors shared setup for a family of policy or dependency tests so multiple cases can reuse the same assertions with different policy modes.

## Important APIs/Data Structures
Defined helpers: `get_and_print_GENERATED_property()` Primary commands: `macro()`, `get_property()`, `message()`, `get_source_file_property()`, `endmacro()`

## Control Flow
Execution enters through helper definitions such as `get_and_print_GENERATED_property()` and then follows the file-level statements that call them.

## Dependencies
The file has no rich internal dependency list; it is mainly consumed directly by its neighboring test harness files.

## Integration Points
Within the allowed subset, it is referenced by `CMP0118-Common-Test10.cmake`, `CMP0118-Common-Test11.cmake`, `CMP0118-Common-Test12.cmake`, `CMP0118-Common-Test13.cmake`, `CMP0118-Common-Test14.cmake`.

## Risks
Key risks are that policy-oriented expectations can become stale when defaults or diagnostics change upstream.

## Test/Build Signals
The signal is mostly indirect: successful configuration or the downstream build outcome tells the harness whether this script behaved as intended.
