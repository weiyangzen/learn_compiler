# Research: sources/gcc/gcc/m2/gm2-libs/RTint.def

## Purpose

The definition module exposes the public interface for `RTint`. The header summary describes it as: RTint.def provides users of the COROUTINES library with the.

## Important APIs/Data Structures

- `DispatchVector = PROCEDURE (CARDINAL, CARDINAL, ADDRESS) ;`
- `InitInputVector`: `PROCEDURE InitInputVector (fd: INTEGER; pri: CARDINAL) : CARDINAL ;`
- `InitOutputVector`: `PROCEDURE InitOutputVector (fd: INTEGER; pri: CARDINAL) : CARDINAL ;`
- `InitTimeVector`: `PROCEDURE InitTimeVector (micro, secs: CARDINAL; pri: CARDINAL) : CARDINAL ;`
- `ReArmTimeVector`: `PROCEDURE ReArmTimeVector (vec: CARDINAL; micro, secs: CARDINAL) ;`
- `GetTimeVector`: `PROCEDURE GetTimeVector (vec: CARDINAL; VAR micro, secs: CARDINAL) ;`
- `AttachVector`: `PROCEDURE AttachVector (vec: CARDINAL; ptr: ADDRESS) : ADDRESS ;`

## Control Flow

The `.def` file does not show implementation internals, so control flow must be inferred from call sequencing. Consumers invoke exported procedures such as `InitInputVector`, `InitOutputVector`, `InitTimeVector`, `ReArmTimeVector`, `GetTimeVector`, `AttachVector`; any branching, buffering, storage management, or error propagation happens in the unseen implementation module or compiler runtime behind this interface.

## Dependencies

- `FROM SYSTEM IMPORT ADDRESS ;`

## Integration Points

- The interface composes with imported modules through the declared types or strings they provide, so downstream code is expected to pass values that already conform to those modules' contracts.
- Even without an explicit `EXPORT` section, the declared procedures and types form the module boundary that peer Modula-2 units consume.
- The presence of raw `ADDRESS` parameters indicates direct runtime or FFI integration points rather than purely type-safe Modula-2 composition.

## Risks

- Raw `ADDRESS` values appear in the public surface, so callers must preserve pointer validity, storage lifetime, and ABI compatibility manually.

## Test/Build Signals

Imports show direct dependencies on `SYSTEM`. The `.def` file itself does not include standalone test hooks, so confidence has to come from consumer modules, compiler-generated code paths, or runtime integration tests.
