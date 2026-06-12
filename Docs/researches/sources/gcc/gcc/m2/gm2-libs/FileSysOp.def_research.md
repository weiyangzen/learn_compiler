# Research: sources/gcc/gcc/m2/gm2-libs/FileSysOp.def

## Purpose

The definition module exposes the public interface for `FileSysOp`. The header summary describes it as: FileSysOp.def provides procedures to manipulate the file system.

## Important APIs/Data Structures

- `Exists`: `PROCEDURE Exists (filename: ARRAY OF CHAR) : BOOLEAN ;`
- `IsDir`: `PROCEDURE IsDir (dirname: ARRAY OF CHAR) : BOOLEAN ;`
- `IsFile`: `PROCEDURE IsFile (filename: ARRAY OF CHAR) : BOOLEAN ;`
- `Unlink`: `PROCEDURE Unlink (filename: ARRAY OF CHAR) : BOOLEAN ;`
- `Access`: `PROCEDURE Access (pathname: ARRAY OF CHAR; mode: AccessMode) : AccessMode ;`

## Control Flow

The `.def` file does not show implementation internals, so control flow must be inferred from call sequencing. Consumers invoke exported procedures such as `Exists`, `IsDir`, `IsFile`, `Unlink`, `Access`; any branching, buffering, storage management, or error propagation happens in the unseen implementation module or compiler runtime behind this interface.

## Dependencies

- `FROM CFileSysOp IMPORT AccessMode ;`

## Integration Points

- The interface composes with imported modules through the declared types or strings they provide, so downstream code is expected to pass values that already conform to those modules' contracts.
- Even without an explicit `EXPORT` section, the declared procedures and types form the module boundary that peer Modula-2 units consume.
- The imported `CFileSysOp.AccessMode` shows this module is a base-type wrapper around lower-level filesystem bindings.

## Risks

- The definition alone does not expose invariants or failure modes, so callers have to infer preconditions from naming and parameter types.

## Test/Build Signals

Imports show direct dependencies on `CFileSysOp`. The `.def` file itself does not include standalone test hooks, so confidence has to come from consumer modules, compiler-generated code paths, or runtime integration tests.
