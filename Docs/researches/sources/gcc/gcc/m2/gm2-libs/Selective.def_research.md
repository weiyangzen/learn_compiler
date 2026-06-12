# Research: sources/gcc/gcc/m2/gm2-libs/Selective.def

## Purpose

The definition module exposes the public interface for `Selective`. The header summary describes it as: Selective.def provides Modula-2 with access to the select(2) primitive.

## Important APIs/Data Structures

- `SetOfFd = ADDRESS ;`
- `Timeval = ADDRESS ;`
- `Select`: `PROCEDURE Select (nooffds: CARDINAL;`
- `InitTime`: `PROCEDURE InitTime (sec, usec: CARDINAL) : Timeval ;`
- `KillTime`: `PROCEDURE KillTime (t: Timeval) : Timeval ;`
- `GetTime`: `PROCEDURE GetTime (t: Timeval; VAR sec, usec: CARDINAL) ;`
- `SetTime`: `PROCEDURE SetTime (t: Timeval; sec, usec: CARDINAL) ;`
- `InitSet`: `PROCEDURE InitSet () : SetOfFd ;`

## Control Flow

The `.def` file does not show implementation internals, so control flow must be inferred from call sequencing. Consumers invoke exported procedures such as `Select`, `InitTime`, `KillTime`, `GetTime`, `SetTime`, `InitSet`; any branching, buffering, storage management, or error propagation happens in the unseen implementation module or compiler runtime behind this interface.

## Dependencies

- `FROM SYSTEM IMPORT ADDRESS ;`

## Integration Points

- The interface composes with imported modules through the declared types or strings they provide, so downstream code is expected to pass values that already conform to those modules' contracts.
- The explicit export list marks this file as a stable surface that other gm2-libs modules or compiler-generated code can bind to directly.
- The presence of raw `ADDRESS` parameters indicates direct runtime or FFI integration points rather than purely type-safe Modula-2 composition.
- The opaque `SetOfFd` and `Timeval` handles clearly map to OS-level select/poll state, so this module is an operating-system boundary inside gm2-libs.

## Risks

- Raw `ADDRESS` values appear in the public surface, so callers must preserve pointer validity, storage lifetime, and ABI compatibility manually.
- The interface is relatively broad, which increases the chance of behavioral drift between the published signatures and the underlying implementation.

## Test/Build Signals

Imports show direct dependencies on `SYSTEM`. The module uses explicit export lists rather than implicit whole-module visibility in some cases, which is a useful signal for API stability. The `.def` file itself does not include standalone test hooks, so confidence has to come from consumer modules, compiler-generated code paths, or runtime integration tests.
