# Research: sources/gcc/gcc/m2/gm2-libs/StdIO.def

## Purpose

The definition module exposes the public interface for `StdIO`. The header summary describes it as: StdIO.def provides general Read and Write procedures.

## Important APIs/Data Structures

- `ProcWrite = PROCEDURE (CHAR) ;`
- `ProcRead  = PROCEDURE (VAR CHAR) ;`
- `Read`: `PROCEDURE Read (VAR ch: CHAR) ;`
- `Write`: `PROCEDURE Write (ch: CHAR) ;`
- `PushOutput`: `PROCEDURE PushOutput (p: ProcWrite) ;`
- `PopOutput`: `PROCEDURE PopOutput ;`
- `GetCurrentOutput`: `PROCEDURE GetCurrentOutput () : ProcWrite ;`
- `PushInput`: `PROCEDURE PushInput (p: ProcRead) ;`

## Control Flow

The `.def` file does not show implementation internals, so control flow must be inferred from call sequencing. Consumers invoke exported procedures such as `Read`, `Write`, `PushOutput`, `PopOutput`, `GetCurrentOutput`, `PushInput`; any branching, buffering, storage management, or error propagation happens in the unseen implementation module or compiler runtime behind this interface.

## Dependencies

- No `FROM ... IMPORT ...` dependencies are declared in the definition module.

## Integration Points

- The explicit export list marks this file as a stable surface that other gm2-libs modules or compiler-generated code can bind to directly.

## Risks

- The definition alone does not expose invariants or failure modes, so callers have to infer preconditions from naming and parameter types.

## Test/Build Signals

The module uses explicit export lists rather than implicit whole-module visibility in some cases, which is a useful signal for API stability. The `.def` file itself does not include standalone test hooks, so confidence has to come from consumer modules, compiler-generated code paths, or runtime integration tests.
