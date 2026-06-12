# Research: sources/cmake/Source/cmDuration.cxx

## Purpose
Implements safe conversion from the project's canonical floating-point duration type to integral second counts by clamping to the destination type's representable range.

## Important APIs/Data Structures
- Template `cmDurationTo<T>(cmDuration)`.
- Explicit instantiations for `int` and `unsigned int`.
- `cmDuration` is `std::chrono::duration<double, std::ratio<1>>`.

## Control Flow
The function first compares the input duration against `duration<T>::max()` and `min()` using `std::common_type` semantics, clamps when out of range, and otherwise uses `duration_cast` to a seconds-based destination type before returning `.count()`.

## Dependencies
Depends only on `cmDuration.h` and `<chrono>`.

## Integration Points
This helper gives downstream code a safer alternative to direct `duration_cast` when converting floating-point seconds into integer APIs or configuration values.

## Risks
Only two explicit instantiations are emitted here, so other template arguments would need the definition visible or additional instantiations elsewhere. The logic assumes second-based ratios and would need review if `cmDuration` changed units.

## Test/Build Signals
Tests should cover clamping at extreme positive and negative values plus exact conversion of ordinary fractional-second inputs.
