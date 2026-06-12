# Research: sources/cmake/Source/cmDuration.h

## Purpose
Defines the canonical duration alias used by this code slice and declares a safe conversion helper for turning floating-point second durations into requested numeric types.

## Important APIs/Data Structures
- `using cmDuration = std::chrono::duration<double, std::ratio<1>>;`
- Template declaration `cmDurationTo<T>(cmDuration)`.
- `extern template` declarations for `int` and `unsigned int`.

## Control Flow
The header communicates that conversions should go through `cmDurationTo` rather than raw `duration_cast` when overflow is possible.

## Dependencies
Depends on `<chrono>` and `<ratio>`.

## Integration Points
Any code in this subset that stores elapsed time as floating-point seconds can include this header and request safe integer conversions.

## Risks
Because the function template is declared but explicitly instantiated elsewhere, adding new conversion target types without exposing the definition can cause link surprises.

## Test/Build Signals
Build-time signal comes from successful linkage of the explicit instantiations. Runtime tests should validate conversion and clamping semantics.
