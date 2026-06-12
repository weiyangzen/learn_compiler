# Research: sources/gcc/gcc/m2/gm2-libs/String.def

## Purpose

The definition module exposes the public interface for `String`. The header summary describes it as: String.def provides output procedures for the String datatype.

## Important APIs/Data Structures

- `Write`: `PROCEDURE Write (f: File; str: String) ;`
- `WriteLn`: `PROCEDURE WriteLn (f: File) ;`

## Control Flow

The `.def` file does not show implementation internals, so control flow must be inferred from call sequencing. Consumers invoke exported procedures such as `Write`, `WriteLn`; any branching, buffering, storage management, or error propagation happens in the unseen implementation module or compiler runtime behind this interface.

## Dependencies

- `FROM DynamicStrings IMPORT String ;`
- `FROM FIO IMPORT File ;`

## Integration Points

- The interface composes with imported modules through the declared types or strings they provide, so downstream code is expected to pass values that already conform to those modules' contracts.
- Even without an explicit `EXPORT` section, the declared procedures and types form the module boundary that peer Modula-2 units consume.
- It integrates `DynamicStrings.String` values with `FIO.File`, acting as a narrow bridge between string and file abstractions.

## Risks

- The definition alone does not expose invariants or failure modes, so callers have to infer preconditions from naming and parameter types.

## Test/Build Signals

Imports show direct dependencies on `DynamicStrings`, `FIO`. The `.def` file itself does not include standalone test hooks, so confidence has to come from consumer modules, compiler-generated code paths, or runtime integration tests.
