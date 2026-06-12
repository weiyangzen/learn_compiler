# Research: sources/gcc/gcc/m2/gm2-libs/SysStorage.def

## Purpose

The definition module exposes the public interface for `SysStorage`. The header summary describes it as: SysStorage.def provides dynamic allocation for the system components.

## Important APIs/Data Structures

- `ALLOCATE`: `PROCEDURE ALLOCATE (VAR a: ADDRESS ; size: CARDINAL) ;`
- `DEALLOCATE`: `PROCEDURE DEALLOCATE (VAR a: ADDRESS ; size: CARDINAL) ;`
- `REALLOCATE`: `PROCEDURE REALLOCATE (VAR a: ADDRESS; size: CARDINAL) ;`
- `Available`: `PROCEDURE Available (size: CARDINAL) : BOOLEAN;`
- `Init`: `PROCEDURE Init ;`

## Control Flow

The `.def` file does not show implementation internals, so control flow must be inferred from call sequencing. Consumers invoke exported procedures such as `ALLOCATE`, `DEALLOCATE`, `REALLOCATE`, `Available`, `Init`; any branching, buffering, storage management, or error propagation happens in the unseen implementation module or compiler runtime behind this interface.

## Dependencies

- `FROM SYSTEM IMPORT ADDRESS ;`

## Integration Points

- The interface composes with imported modules through the declared types or strings they provide, so downstream code is expected to pass values that already conform to those modules' contracts.
- The explicit export list marks this file as a stable surface that other gm2-libs modules or compiler-generated code can bind to directly.
- The presence of raw `ADDRESS` parameters indicates direct runtime or FFI integration points rather than purely type-safe Modula-2 composition.

## Risks

- Raw `ADDRESS` values appear in the public surface, so callers must preserve pointer validity, storage lifetime, and ABI compatibility manually.

## Test/Build Signals

Imports show direct dependencies on `SYSTEM`. The module uses explicit export lists rather than implicit whole-module visibility in some cases, which is a useful signal for API stability. The `.def` file itself does not include standalone test hooks, so confidence has to come from consumer modules, compiler-generated code paths, or runtime integration tests.
