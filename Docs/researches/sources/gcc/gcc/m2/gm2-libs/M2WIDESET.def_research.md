# Research: sources/gcc/gcc/m2/gm2-libs/M2WIDESET.def

## Purpose

The definition module exposes the public interface for `M2WIDESET`. The header summary describes it as: Description: provides runtime capability for wide sets.

## Important APIs/Data Structures

- `Or`: `PROCEDURE Or (VAR dest: ARRAY OF BYTE; left, right: ARRAY OF BYTE;`
- `And`: `PROCEDURE And (VAR dest: ARRAY OF BYTE; left, right: ARRAY OF BYTE;`
- `Not`: `PROCEDURE Not (VAR dest: ARRAY OF BYTE; expr: ARRAY OF BYTE;`
- `Incl`: `PROCEDURE Incl (VAR dest: ARRAY OF BYTE; bit: CARDINAL) ;`
- `Excl`: `PROCEDURE Excl (VAR dest: ARRAY OF BYTE; bit: CARDINAL) ;`
- `In`: `PROCEDURE In (VAR expr: ARRAY OF BYTE; bit: CARDINAL) : BOOLEAN ;`

## Control Flow

The `.def` file does not show implementation internals, so control flow must be inferred from call sequencing. Consumers invoke exported procedures such as `Or`, `And`, `Not`, `Incl`, `Excl`, `In`; any branching, buffering, storage management, or error propagation happens in the unseen implementation module or compiler runtime behind this interface.

## Dependencies

- `FROM SYSTEM IMPORT BYTE ;`

## Integration Points

- The interface composes with imported modules through the declared types or strings they provide, so downstream code is expected to pass values that already conform to those modules' contracts.
- Even without an explicit `EXPORT` section, the declared procedures and types form the module boundary that peer Modula-2 units consume.

## Risks

- The definition alone does not expose invariants or failure modes, so callers have to infer preconditions from naming and parameter types.
- The interface is relatively broad, which increases the chance of behavioral drift between the published signatures and the underlying implementation.

## Test/Build Signals

Imports show direct dependencies on `SYSTEM`. The `.def` file itself does not include standalone test hooks, so confidence has to come from consumer modules, compiler-generated code paths, or runtime integration tests.
