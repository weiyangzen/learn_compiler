# Research: sources/gcc/gcc/m2/gm2-libs/SFIO.def

## Purpose

The definition module exposes the public interface for `SFIO`. The header summary describes it as: SFIO.def provides a String interface to the opening routines of FIO.

## Important APIs/Data Structures

- `Exists`: `PROCEDURE Exists (fname: String) : BOOLEAN ;`
- `OpenToRead`: `PROCEDURE OpenToRead (fname: String) : File ;`
- `OpenToWrite`: `PROCEDURE OpenToWrite (fname: String) : File ;`
- `OpenForRandom`: `PROCEDURE OpenForRandom (fname: String; towrite, newfile: BOOLEAN) : File ;`
- `WriteS`: `PROCEDURE WriteS (file: File; s: String) : String ;`
- `ReadS`: `PROCEDURE ReadS (file: File) : String ;`

## Control Flow

The `.def` file does not show implementation internals, so control flow must be inferred from call sequencing. Consumers invoke exported procedures such as `Exists`, `OpenToRead`, `OpenToWrite`, `OpenForRandom`, `WriteS`, `ReadS`; any branching, buffering, storage management, or error propagation happens in the unseen implementation module or compiler runtime behind this interface.

## Dependencies

- `FROM DynamicStrings IMPORT String ;`
- `FROM FIO IMPORT File ;`

## Integration Points

- The interface composes with imported modules through the declared types or strings they provide, so downstream code is expected to pass values that already conform to those modules' contracts.
- Even without an explicit `EXPORT` section, the declared procedures and types form the module boundary that peer Modula-2 units consume.
- This is the dynamic-string adaptation layer for the lower-level `FIO` file API.

## Risks

- The definition alone does not expose invariants or failure modes, so callers have to infer preconditions from naming and parameter types.

## Test/Build Signals

Imports show direct dependencies on `DynamicStrings`, `FIO`. The `.def` file itself does not include standalone test hooks, so confidence has to come from consumer modules, compiler-generated code paths, or runtime integration tests.
