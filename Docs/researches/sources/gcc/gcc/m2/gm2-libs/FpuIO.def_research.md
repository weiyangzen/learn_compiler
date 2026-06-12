# Research: sources/gcc/gcc/m2/gm2-libs/FpuIO.def

## Purpose

The definition module exposes the public interface for `FpuIO`. The header summary describes it as: FpuIO.def Implements a fixed format input/output for REAL/LONGREAL.

## Important APIs/Data Structures

- `ReadReal`: `PROCEDURE ReadReal (VAR x: REAL) ;`
- `WriteReal`: `PROCEDURE WriteReal (x: REAL; TotalWidth, FractionWidth: CARDINAL) ;`
- `StrToReal`: `PROCEDURE StrToReal (a: ARRAY OF CHAR ; VAR x: REAL) ;`
- `RealToStr`: `PROCEDURE RealToStr (x: REAL; TotalWidth, FractionWidth: CARDINAL;`
- `ReadLongReal`: `PROCEDURE ReadLongReal (VAR x: LONGREAL) ;`
- `WriteLongReal`: `PROCEDURE WriteLongReal (x: LONGREAL;`

## Control Flow

The `.def` file does not show implementation internals, so control flow must be inferred from call sequencing. Consumers invoke exported procedures such as `ReadReal`, `WriteReal`, `StrToReal`, `RealToStr`, `ReadLongReal`, `WriteLongReal`; any branching, buffering, storage management, or error propagation happens in the unseen implementation module or compiler runtime behind this interface.

## Dependencies

- No `FROM ... IMPORT ...` dependencies are declared in the definition module.

## Integration Points

- The explicit export list marks this file as a stable surface that other gm2-libs modules or compiler-generated code can bind to directly.

## Risks

- The definition alone does not expose invariants or failure modes, so callers have to infer preconditions from naming and parameter types.
- The interface is relatively broad, which increases the chance of behavioral drift between the published signatures and the underlying implementation.

## Test/Build Signals

The module uses explicit export lists rather than implicit whole-module visibility in some cases, which is a useful signal for API stability. The `.def` file itself does not include standalone test hooks, so confidence has to come from consumer modules, compiler-generated code paths, or runtime integration tests.
