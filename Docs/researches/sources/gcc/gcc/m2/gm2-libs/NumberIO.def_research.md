# Research: sources/gcc/gcc/m2/gm2-libs/NumberIO.def

## Purpose

The definition module exposes the public interface for `NumberIO`. The header summary describes it as: NumberIO.def provides conversion of ordinal numbers.

## Important APIs/Data Structures

- `ReadCard`: `PROCEDURE ReadCard (VAR x: CARDINAL) ;`
- `WriteCard`: `PROCEDURE WriteCard (x, n: CARDINAL) ;`
- `ReadHex`: `PROCEDURE ReadHex (VAR x: CARDINAL) ;`
- `WriteHex`: `PROCEDURE WriteHex (x, n: CARDINAL) ;`
- `ReadInt`: `PROCEDURE ReadInt (VAR x: INTEGER) ;`
- `WriteInt`: `PROCEDURE WriteInt (x: INTEGER ; n: CARDINAL) ;`

## Control Flow

The `.def` file does not show implementation internals, so control flow must be inferred from call sequencing. Consumers invoke exported procedures such as `ReadCard`, `WriteCard`, `ReadHex`, `WriteHex`, `ReadInt`, `WriteInt`; any branching, buffering, storage management, or error propagation happens in the unseen implementation module or compiler runtime behind this interface.

## Dependencies

- No `FROM ... IMPORT ...` dependencies are declared in the definition module.

## Integration Points

- The explicit export list marks this file as a stable surface that other gm2-libs modules or compiler-generated code can bind to directly.

## Risks

- The definition alone does not expose invariants or failure modes, so callers have to infer preconditions from naming and parameter types.
- The interface is relatively broad, which increases the chance of behavioral drift between the published signatures and the underlying implementation.

## Test/Build Signals

The module uses explicit export lists rather than implicit whole-module visibility in some cases, which is a useful signal for API stability. The `.def` file itself does not include standalone test hooks, so confidence has to come from consumer modules, compiler-generated code paths, or runtime integration tests.
