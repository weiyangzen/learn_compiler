# Research: sources/gcc/gcc/m2/gm2-libs/CFileSysOp.def

## Purpose
`CFileSysOp` defines the public surface for the `CFileSysOp` unit and documents how callers are expected to use it.

## Important APIs/data structures
- Type layer: `AccessMode, AccessStatus`.
- Procedure/API entry points: `Unlink`, `Access`, `IsDir`, `IsFile`, `Exists`.
- Source comments highlight: `Unlink` Access - test access to a path or file. The behavior is the same as defined in access(2). Except that on A_FAIL is only used during the return result indicating the underlying C access has returned -1 (and errno can be checked).; `IsDir` IsFile - return true if filename is a regular file.; `IsFile` Exists - return true if pathname exists..

## Control flow
- The interface is organized in source order around `Unlink, Access, IsDir, IsFile, Exists`.
- Because this is a `.def` interface, the main flow signal comes from grouped declarations and the comments above them, not from executable statements.
- Commented routines such as `Unlink, IsDir, IsFile` provide the strongest hints about preconditions, result channels, and expected call sequencing.

## Dependencies
- Declared module dependencies: `SYSTEM (ADDRESS)`.
- Placement under `gm2-libs` suggests it is a general GNU Modula-2 support module used outside the strict ISO compatibility layer.

## Integration points
- `CFileSysOp` sits on a typed I/O boundary: callers import it to translate generic channels, files, or device handles into higher-level text, numeric, or stream operations.
- Its integration edges are visible in the imported types and modules: `SYSTEM (ADDRESS)`.
- External code binds to the interface through `Unlink, Access, IsDir, IsFile, Exists` and whatever implementation module or C bridge fulfills those signatures.

## Risks
- Most routines imply external state such as files, channels, sockets, or device tables; errors will often surface through status/result side channels instead of exceptions alone.
- Opaque or underspecified types such as `AccessMode, AccessStatus` make correct ownership and lifetime rules dependent on external documentation or the implementation body.

## Test/build signals
- Import lists provide an immediate smoke-test hint: if dependent modules such as the imported channel, runtime, or system units fail to build, this interface cannot be compiled or exercised meaningfully.
- A basic regression harness would at minimum compile a client that imports `CFileSysOp` and touches representative entry points such as `Unlink, Access, IsDir, IsFile, Exists`.
- The presence of low-level attributes, signal hooks, or raw addresses suggests cross-target build and runtime smoke tests are more valuable than pure syntax checks.
