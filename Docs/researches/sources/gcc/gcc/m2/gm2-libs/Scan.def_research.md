# Research: sources/gcc/gcc/m2/gm2-libs/Scan.def

## Purpose

The definition module exposes the public interface for `Scan`. The header summary describes it as: Limitation only allows one source file at.

## Important APIs/Data Structures

- `OpenSource`: `PROCEDURE OpenSource (a: ARRAY OF CHAR) : BOOLEAN ;`
- `CloseSource`: `PROCEDURE CloseSource ;`
- `GetNextSymbol`: `PROCEDURE GetNextSymbol (VAR a: ARRAY OF CHAR) ;`
- `WriteError`: `PROCEDURE WriteError (a: ARRAY OF CHAR) ;`
- `TerminateOnError`: `PROCEDURE TerminateOnError ;`
- `DefineComments`: `PROCEDURE DefineComments (Start, End: ARRAY OF CHAR; eoln: BOOLEAN) ;`

## Control Flow

The `.def` file does not show implementation internals, so control flow must be inferred from call sequencing. Consumers invoke exported procedures such as `OpenSource`, `CloseSource`, `GetNextSymbol`, `WriteError`, `TerminateOnError`, `DefineComments`; any branching, buffering, storage management, or error propagation happens in the unseen implementation module or compiler runtime behind this interface.

## Dependencies

- No `FROM ... IMPORT ...` dependencies are declared in the definition module.

## Integration Points

- The explicit export list marks this file as a stable surface that other gm2-libs modules or compiler-generated code can bind to directly.

## Risks

- The definition alone does not expose invariants or failure modes, so callers have to infer preconditions from naming and parameter types.

## Test/Build Signals

The module uses explicit export lists rather than implicit whole-module visibility in some cases, which is a useful signal for API stability. The `.def` file itself does not include standalone test hooks, so confidence has to come from consumer modules, compiler-generated code paths, or runtime integration tests.
