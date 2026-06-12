# Research: sources/gcc/gcc/config/arm/arm-flags.h

## Purpose
This header defines a legacy bitmask namespace for a small set of ARM tuning and capability flags. It is intentionally constrained and explicitly marked as historical rather than an extensible tuning interface.

## Important APIs/data structures
- Macros `TF_LDSCHED`, `TF_WBUF`, `TF_CO_PROC`, `TF_SMALLMUL`, `TF_STRONG`, `TF_XSCALE`, and `TF_NO_MODE32`.
- Each flag occupies one bit in an unsigned integer mask and is meant to be consumed by older tuning tables or compatibility code.

## Control flow
There is no executable control flow. The header influences control flow elsewhere by enabling bit tests in target selection or scheduling/tuning code.

## Dependencies
- No external declarations beyond standard preprocessing.
- Implicit dependency on target code that still interprets these masks.

## Integration points
- Used by ARM backend tuning logic that still carries legacy flag fields.
- Serves as a shared symbolic definition layer so old mask values do not become anonymous constants in implementation files.

## Risks
- The header warns not to add new flags, so continued dependence on it can slow migration to richer tuning tables.
- Because these are raw bit values, accidental reuse or cross-field mixing would be silent.
- Legacy masks can obscure intent compared with structured tuning descriptors.

## Test/build signals
- Validation is indirect: code that consumes these bits must still behave correctly for legacy CPUs.
- Build-time issues are unlikely unless a consumer expects a removed or renamed macro.
