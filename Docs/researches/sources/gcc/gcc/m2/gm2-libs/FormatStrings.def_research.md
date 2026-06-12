# Research: sources/gcc/gcc/m2/gm2-libs/FormatStrings.def

## Purpose

The definition module exposes the public interface for `FormatStrings`. The header summary describes it as: FormatStrings.def provides a pseudo printf capability.

## Important APIs/Data Structures

- `Sprintf0`: `PROCEDURE Sprintf0 (fmt: String) : String ;`
- `Sprintf1`: `PROCEDURE Sprintf1 (fmt: String; w: ARRAY OF BYTE) : String ;`
- `Sprintf2`: `PROCEDURE Sprintf2 (fmt: String; w1, w2: ARRAY OF BYTE) : String ;`
- `Sprintf3`: `PROCEDURE Sprintf3 (fmt: String; w1, w2, w3: ARRAY OF BYTE) : String ;`
- `Sprintf4`: `PROCEDURE Sprintf4 (fmt: String;`
- `HandleEscape`: `PROCEDURE HandleEscape (s: String) : String ;`

## Control Flow

The `.def` file does not show implementation internals, so control flow must be inferred from call sequencing. Consumers invoke exported procedures such as `Sprintf0`, `Sprintf1`, `Sprintf2`, `Sprintf3`, `Sprintf4`, `HandleEscape`; any branching, buffering, storage management, or error propagation happens in the unseen implementation module or compiler runtime behind this interface.

## Dependencies

- `FROM SYSTEM IMPORT BYTE ;`
- `FROM DynamicStrings IMPORT String ;`

## Integration Points

- The interface composes with imported modules through the declared types or strings they provide, so downstream code is expected to pass values that already conform to those modules' contracts.
- The explicit export list marks this file as a stable surface that other gm2-libs modules or compiler-generated code can bind to directly.

## Risks

- The definition alone does not expose invariants or failure modes, so callers have to infer preconditions from naming and parameter types.

## Test/Build Signals

Imports show direct dependencies on `SYSTEM`, `DynamicStrings`. The module uses explicit export lists rather than implicit whole-module visibility in some cases, which is a useful signal for API stability. The `.def` file itself does not include standalone test hooks, so confidence has to come from consumer modules, compiler-generated code paths, or runtime integration tests.
