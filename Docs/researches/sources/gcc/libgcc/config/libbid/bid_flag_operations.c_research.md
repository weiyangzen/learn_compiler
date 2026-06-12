# Research: sources/gcc/libgcc/config/libbid/bid_flag_operations.c

## Purpose
`bid_flag_operations.c` provides the non-arithmetic control surface for decimal runtime state: raising, clearing, saving, restoring, and testing exception flags; getting and setting rounding mode; and reporting IEEE-754 capability markers.

## Important APIs/Data Structures
- Exception-flag operations:
  - `signalException`
  - `lowerFlags`
  - `testFlags`
  - `testSavedFlags`
  - `restoreFlags`
  - `saveFlags`
- Rounding-mode operations:
  - `getDecimalRoundingDirection`
  - `setDecimalRoundingDirection`
- Capability helpers:
  - `is754`
  - `is754R`
- Core state abstractions are not declared here directly, but the file depends on:
  - `pfpsf` for the active flags word
  - `rnd_mode` / `prnd_mode` for rounding state
  - `BID_IEEE_FLAGS`, `INVALID_EXCEPTION`, `INEXACT_EXCEPTION`, and related masks

## Control Flow
This file is dominated by configuration-driven variants:
1. Each API compiles differently depending on `DECIMAL_CALL_BY_REFERENCE`.
2. Rounding-mode helpers further branch on whether rounding is global or local.
3. Exception APIs simply mask and combine bits:
  - `signalException` ORs selected IEEE flags into the active flags word.
  - `lowerFlags` clears selected bits.
  - `testFlags` / `testSavedFlags` intersect a mask with current or saved state.
  - `restoreFlags` clears the selected mask then re-applies the requested values.
  - `saveFlags` snapshots the masked subset.
4. `setDecimalRoundingDirection` validates that the requested mode is one of the supported enumerators before committing it.
5. `is754` returns `0` while `is754R` returns `1`, advertising the runtime as targeting the revised IEEE decimal model rather than the older baseline.

## Dependencies
- Includes `bid_internal.h`.
- Relies on macro contracts established in `bid_conf.h` for state storage and parameter lists.

## Integration Points
- `bid_decimal_globals.c` supplies the global rounding and exception storage when global-state mode is enabled.
- Arithmetic and conversion routines set `INEXACT_EXCEPTION` and other flags through the same `pfpsf` abstraction this file manipulates.
- External callers can use these helpers to manage libbid status without invoking a numeric operation.

## Risks
- The behavior matrix is compile-time configurable, so rarely built combinations may drift. The by-value/local-rounding variant even notes that changing the mode is not useful because the new value cannot escape the call.
- Because these APIs are simple wrappers around bitmasks, they assume all callers share the same interpretation of `BID_IEEE_FLAGS`.
- Global rounding mode changes are process-thread state changes, so callers must manage ordering explicitly when multiple decimal operations run in the same thread.

## Test/Build Signals
- A good build matrix includes:
  - `DECIMAL_CALL_BY_REFERENCE` on and off
  - `DECIMAL_GLOBAL_ROUNDING` on and off
  - `DECIMAL_GLOBAL_EXCEPTION_FLAGS` on and off
- Runtime tests should verify:
  - each exception helper preserves bits outside the selected mask
  - `saveFlags` + `restoreFlags` round-trip state
  - invalid rounding-mode values are ignored
  - `is754()` remains false while `is754R()` remains true
