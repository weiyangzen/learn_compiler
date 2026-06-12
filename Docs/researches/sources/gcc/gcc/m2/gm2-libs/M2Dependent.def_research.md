# Research: sources/gcc/gcc/m2/gm2-libs/M2Dependent.def

## Purpose

The definition module exposes the public interface for `M2Dependent`, defining the types and procedures other gm2-libs components are expected to import.

## Important APIs/Data Structures

- `ArgCVEnvP = PROCEDURE (INTEGER, ADDRESS, ADDRESS) ;`
- `ConstructModules`: `PROCEDURE ConstructModules (applicationmodule, libname, overrideliborder: ADDRESS;`
- `DeconstructModules`: `PROCEDURE DeconstructModules (applicationmodule, libname: ADDRESS;`
- `RegisterModule`: `PROCEDURE RegisterModule (modulename, libname: ADDRESS;`
- `RequestDependant`: `PROCEDURE RequestDependant (modulename, libname, dependantmodule, dependantlibname: ADDRESS) ;`
- `InstallTerminationProcedure`: `PROCEDURE InstallTerminationProcedure (p: PROC) : BOOLEAN ;`
- `ExecuteInitialProcedures`: `PROCEDURE ExecuteInitialProcedures ;`

## Control Flow

The `.def` file does not show implementation internals, so control flow must be inferred from call sequencing. Consumers invoke exported procedures such as `ConstructModules`, `DeconstructModules`, `RegisterModule`, `RequestDependant`, `InstallTerminationProcedure`, `ExecuteInitialProcedures`; any branching, buffering, storage management, or error propagation happens in the unseen implementation module or compiler runtime behind this interface.

## Dependencies

- `FROM SYSTEM IMPORT ADDRESS ;`

## Integration Points

- The interface composes with imported modules through the declared types or strings they provide, so downstream code is expected to pass values that already conform to those modules' contracts.
- Even without an explicit `EXPORT` section, the declared procedures and types form the module boundary that peer Modula-2 units consume.
- The presence of raw `ADDRESS` parameters indicates direct runtime or FFI integration points rather than purely type-safe Modula-2 composition.

## Risks

- Raw `ADDRESS` values appear in the public surface, so callers must preserve pointer validity, storage lifetime, and ABI compatibility manually.

## Test/Build Signals

Imports show direct dependencies on `SYSTEM`. The `.def` file itself does not include standalone test hooks, so confidence has to come from consumer modules, compiler-generated code paths, or runtime integration tests.
