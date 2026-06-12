# Research: sources/gcc/gcc/m2/gm2-libs/M2Diagnostic.def

## Purpose

The definition module exposes the public interface for `M2Diagnostic`. The header summary describes it as: M2Diagnotic provides memory and time diagnosics to the user.

## Important APIs/Data Structures

- `Diagnostic ;`
- `DiagProc = PROCEDURE (Diagnostic) ;`
- `InitTimeDiagnostic`: `PROCEDURE InitTimeDiagnostic (name, format: ARRAY OF CHAR) : Diagnostic ;`
- `EnterDiagnostic`: `PROCEDURE EnterDiagnostic (TimeDiag: Diagnostic) ;`
- `ExitDiagnostic`: `PROCEDURE ExitDiagnostic (TimeDiag: Diagnostic) ;`
- `InitMemDiagnostic`: `PROCEDURE InitMemDiagnostic (name, format: ARRAY OF CHAR) : Diagnostic ;`
- `MemIncr`: `PROCEDURE MemIncr (MemDiag: Diagnostic; paramno: CARDINAL; incr: CARDINAL) ;`
- `MemDecr`: `PROCEDURE MemDecr (MemDiag: Diagnostic; paramno: CARDINAL; decr: CARDINAL) ;`

## Control Flow

The `.def` file does not show implementation internals, so control flow must be inferred from call sequencing. Consumers invoke exported procedures such as `InitTimeDiagnostic`, `EnterDiagnostic`, `ExitDiagnostic`, `InitMemDiagnostic`, `MemIncr`, `MemDecr`; any branching, buffering, storage management, or error propagation happens in the unseen implementation module or compiler runtime behind this interface.

## Dependencies

- `FROM DynamicStrings IMPORT String ;`

## Integration Points

- The interface composes with imported modules through the declared types or strings they provide, so downstream code is expected to pass values that already conform to those modules' contracts.
- Even without an explicit `EXPORT` section, the declared procedures and types form the module boundary that peer Modula-2 units consume.

## Risks

- The module uses opaque handles or forward-declared types, which keeps representation private but means misuse is only caught at runtime.
- The interface is relatively broad, which increases the chance of behavioral drift between the published signatures and the underlying implementation.

## Test/Build Signals

Imports show direct dependencies on `DynamicStrings`. The `.def` file itself does not include standalone test hooks, so confidence has to come from consumer modules, compiler-generated code paths, or runtime integration tests.
