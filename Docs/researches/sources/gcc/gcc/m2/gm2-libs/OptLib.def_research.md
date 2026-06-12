# Research: sources/gcc/gcc/m2/gm2-libs/OptLib.def

## Purpose

The definition module exposes the public interface for `OptLib`. The header summary describes it as: OptLib.def allows users to manipulate Argv/Argc.

## Important APIs/Data Structures

- `Option ;`
- `InitOption`: `PROCEDURE InitOption (argc: INTEGER; argv: ADDRESS) : Option ;`
- `KillOption`: `PROCEDURE KillOption (o: Option) : Option ;`
- `Dup`: `PROCEDURE Dup (o: Option) : Option ;`
- `Slice`: `PROCEDURE Slice (o: Option; low, high: INTEGER) : Option ;`
- `IndexStrCmp`: `PROCEDURE IndexStrCmp (o: Option; s: String) : INTEGER ;`
- `IndexStrNCmp`: `PROCEDURE IndexStrNCmp (o: Option; s: String) : INTEGER ;`

## Control Flow

The `.def` file does not show implementation internals, so control flow must be inferred from call sequencing. Consumers invoke exported procedures such as `InitOption`, `KillOption`, `Dup`, `Slice`, `IndexStrCmp`, `IndexStrNCmp`; any branching, buffering, storage management, or error propagation happens in the unseen implementation module or compiler runtime behind this interface.

## Dependencies

- `FROM SYSTEM IMPORT ADDRESS ;`
- `FROM DynamicStrings IMPORT String ;`

## Integration Points

- The interface composes with imported modules through the declared types or strings they provide, so downstream code is expected to pass values that already conform to those modules' contracts.
- Even without an explicit `EXPORT` section, the declared procedures and types form the module boundary that peer Modula-2 units consume.
- The presence of raw `ADDRESS` parameters indicates direct runtime or FFI integration points rather than purely type-safe Modula-2 composition.

## Risks

- Raw `ADDRESS` values appear in the public surface, so callers must preserve pointer validity, storage lifetime, and ABI compatibility manually.
- The module uses opaque handles or forward-declared types, which keeps representation private but means misuse is only caught at runtime.

## Test/Build Signals

Imports show direct dependencies on `SYSTEM`, `DynamicStrings`. The `.def` file itself does not include standalone test hooks, so confidence has to come from consumer modules, compiler-generated code paths, or runtime integration tests.
