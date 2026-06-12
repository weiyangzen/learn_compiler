# Research: sources/gcc/gcc/m2/gm2-libs/PushBackInput.def

## Purpose

The definition module exposes the public interface for `PushBackInput`. The header summary describes it as: PushBackInput.def provides a method for pushing back and consuming input.

## Important APIs/Data Structures

- `Open`: `PROCEDURE Open (a: ARRAY OF CHAR) : File ;`
- `GetCh`: `PROCEDURE GetCh (f: File) : CHAR ;`
- `PutCh`: `PROCEDURE PutCh (ch: CHAR) : CHAR ;`
- `PutString`: `PROCEDURE PutString (a: ARRAY OF CHAR) ;`
- `PutStr`: `PROCEDURE PutStr (s: String) ;`
- `Error`: `PROCEDURE Error (a: ARRAY OF CHAR) ;`

## Control Flow

The `.def` file does not show implementation internals, so control flow must be inferred from call sequencing. Consumers invoke exported procedures such as `Open`, `GetCh`, `PutCh`, `PutString`, `PutStr`, `Error`; any branching, buffering, storage management, or error propagation happens in the unseen implementation module or compiler runtime behind this interface.

## Dependencies

- `FROM FIO IMPORT File ;`
- `FROM DynamicStrings IMPORT String ;`

## Integration Points

- The interface composes with imported modules through the declared types or strings they provide, so downstream code is expected to pass values that already conform to those modules' contracts.
- The explicit export list marks this file as a stable surface that other gm2-libs modules or compiler-generated code can bind to directly.

## Risks

- The definition alone does not expose invariants or failure modes, so callers have to infer preconditions from naming and parameter types.
- The interface is relatively broad, which increases the chance of behavioral drift between the published signatures and the underlying implementation.

## Test/Build Signals

Imports show direct dependencies on `FIO`, `DynamicStrings`. The module uses explicit export lists rather than implicit whole-module visibility in some cases, which is a useful signal for API stability. The `.def` file itself does not include standalone test hooks, so confidence has to come from consumer modules, compiler-generated code paths, or runtime integration tests.
