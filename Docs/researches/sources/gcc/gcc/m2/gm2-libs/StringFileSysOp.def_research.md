# Research: sources/gcc/gcc/m2/gm2-libs/StringFileSysOp.def

## Purpose

The definition module exposes the public interface for `StringFileSysOp`. The header summary describes it as: StringFileSysOp.def provides procedures to manipulate the file system.

## Important APIs/Data Structures

- `Exists`: `PROCEDURE Exists (filename: String) : BOOLEAN ;`
- `IsDir`: `PROCEDURE IsDir (dirname: String) : BOOLEAN ;`
- `IsFile`: `PROCEDURE IsFile (filename: String) : BOOLEAN ;`
- `Unlink`: `PROCEDURE Unlink (filename: String) : BOOLEAN ;`
- `Access`: `PROCEDURE Access (pathname: String; mode: AccessMode) : AccessMode ;`

## Control Flow

The `.def` file does not show implementation internals, so control flow must be inferred from call sequencing. Consumers invoke exported procedures such as `Exists`, `IsDir`, `IsFile`, `Unlink`, `Access`; any branching, buffering, storage management, or error propagation happens in the unseen implementation module or compiler runtime behind this interface.

## Dependencies

- `FROM DynamicStrings IMPORT String ;`
- `FROM CFileSysOp IMPORT AccessMode ;`

## Integration Points

- The interface composes with imported modules through the declared types or strings they provide, so downstream code is expected to pass values that already conform to those modules' contracts.
- Even without an explicit `EXPORT` section, the declared procedures and types form the module boundary that peer Modula-2 units consume.
- This is the dynamic-string counterpart to `FileSysOp`, translating the filesystem surface to `DynamicStrings.String` inputs.

## Risks

- The definition alone does not expose invariants or failure modes, so callers have to infer preconditions from naming and parameter types.

## Test/Build Signals

Imports show direct dependencies on `DynamicStrings`, `CFileSysOp`. The `.def` file itself does not include standalone test hooks, so confidence has to come from consumer modules, compiler-generated code paths, or runtime integration tests.
