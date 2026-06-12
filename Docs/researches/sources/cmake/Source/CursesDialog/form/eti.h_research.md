# Research: sources/cmake/Source/CursesDialog/form/eti.h

## Purpose
Defines the numeric error/status codes used by the bundled form library. It serves as a compact compatibility header mirroring the ETI-style constants expected by form API consumers.

## Important APIs/Data Structures
The file provides macros such as `E_OK`, `E_SYSTEM_ERROR`, `E_BAD_ARGUMENT`, `E_POSTED`, `E_CONNECTED`, `E_INVALID_FIELD`, and `E_CURRENT`. There are no functions or structs.

## Control Flow
This header contributes compile-time constants only. Runtime control flow in the form library uses these negative return codes to signal validation, posting, connection, and state-machine failures.

## Dependencies
It has no code dependencies beyond the include guard. Other bundled form sources and any callers using the form API depend on these symbolic names for error handling.

## Integration Points
`form.h` includes this header, making the constants part of the public bundled form API that C++ curses widgets indirectly rely on. Setter functions across the `form/` sources return these codes.

## Risks
Because these are plain macros, any numeric mismatch with expected system form semantics could create confusing behavior when mixed with external curses/form assumptions. The header also offers no namespacing protection beyond the traditional guard.

## Test/Build Signals
Build success mostly depends on the header being found and included consistently. Runtime signals appear indirectly through error codes returned by form operations during invalid state transitions.
