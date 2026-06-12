# Research: sources/gcc/gcc/m2/gm2-libs/Indexing.def

## Purpose

The definition module exposes the public interface for `Indexing`. The header summary describes it as: Indexing.def provides a dynamic indexing mechanism for CARDINAL.

## Important APIs/Data Structures

- `Index ;`
- `IndexProcedure = PROCEDURE (ADDRESS) ;`
- `InitIndexTuned`: `PROCEDURE InitIndexTuned (low, minsize, growfactor: CARDINAL) : Index ;`
- `InitIndex`: `PROCEDURE InitIndex (low: CARDINAL) : Index ;`
- `KillIndex`: `PROCEDURE KillIndex (i: Index) : Index ;`
- `DebugIndex`: `PROCEDURE DebugIndex (i: Index) : Index ;`
- `InBounds`: `PROCEDURE InBounds (i: Index; n: CARDINAL) : BOOLEAN ;`
- `HighIndice`: `PROCEDURE HighIndice (i: Index) : CARDINAL ;`

## Control Flow

The `.def` file does not show implementation internals, so control flow must be inferred from call sequencing. Consumers invoke exported procedures such as `InitIndexTuned`, `InitIndex`, `KillIndex`, `DebugIndex`, `InBounds`, `HighIndice`; any branching, buffering, storage management, or error propagation happens in the unseen implementation module or compiler runtime behind this interface.

## Dependencies

- `FROM SYSTEM IMPORT ADDRESS ;`

## Integration Points

- The interface composes with imported modules through the declared types or strings they provide, so downstream code is expected to pass values that already conform to those modules' contracts.
- Even without an explicit `EXPORT` section, the declared procedures and types form the module boundary that peer Modula-2 units consume.
- The presence of raw `ADDRESS` parameters indicates direct runtime or FFI integration points rather than purely type-safe Modula-2 composition.

## Risks

- Raw `ADDRESS` values appear in the public surface, so callers must preserve pointer validity, storage lifetime, and ABI compatibility manually.
- The module uses opaque handles or forward-declared types, which keeps representation private but means misuse is only caught at runtime.
- The interface is relatively broad, which increases the chance of behavioral drift between the published signatures and the underlying implementation.

## Test/Build Signals

Imports show direct dependencies on `SYSTEM`. The `.def` file itself does not include standalone test hooks, so confidence has to come from consumer modules, compiler-generated code paths, or runtime integration tests.
