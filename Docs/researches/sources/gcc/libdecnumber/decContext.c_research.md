# Research: sources/gcc/libdecnumber/decContext.c

## Purpose
`decContext.c` implements the decNumber arithmetic-context support layer. It manages default context initialization, rounding-mode access, status-bit save/restore/test operations, string conversion for condition codes, trap raising, endian self-checking, and shared numeric helper tables used elsewhere in libdecnumber.

## Important APIs/Data Structures
- Core context mutators/accessors are `decContextDefault`, `decContextClearStatus`, `decContextZeroStatus`, `decContextRestoreStatus`, `decContextSaveStatus`, `decContextGetStatus`, `decContextSetRounding`, and `decContextGetRounding`.
- Status-setting entry points are split between trapping and non-trapping forms: `decContextSetStatus`, `decContextSetStatusQuiet`, `decContextSetStatusFromString`, and `decContextSetStatusFromStringQuiet`.
- Status interrogation/stringification is handled by `decContextTestStatus`, `decContextTestSavedStatus`, and `decContextStatusToString`.
- Global helper tables exported here are `DECSTICKYTAB`, used during reround/sticky-digit collapse, and `DECPOWERS`, a cached `10^n` table for `0 <= n <= 9`.
- Endianness support uses the local `mfcone`/`mfctop` trick and `LITEND` macro, with `decContextTestEndian` comparing the runtime-detected byte order against compile-time `DECLITEND`.

## Control Flow
- `decContextDefault` writes a baseline ANSI-style context first, then switches on `kind` to override precision, exponent bounds, rounding, traps, and clamp behavior for decimal32/64/128 presets. Unknown kinds preserve a valid context but also set `DEC_Invalid_operation`.
- `decContextSetStatus` ORs in the supplied status and raises `SIGFPE` if any of the new bits intersect `context->traps`. The quiet variant skips the signal.
- String-to-status functions are linear `strcmp` dispatch chains. They map well-known `DEC_Condition_*` strings to individual exception bits, return the original context unchanged for the zero-condition string, and return `NULL` for multiple-status/unknown labels.
- `decContextStatusToString` performs the inverse mapping, prioritizing the five IEEE conditions first because some other flags can be ambiguous depending on configuration.
- `decContextTestEndian` computes the actual platform endianness from a static integer, compares it against `DECLITEND`, optionally prints a warning in `DECCHECK` builds, and returns `0`, `1`, or `-1` to indicate match or correction direction.

## Dependencies
- Includes standard `string.h` for `strcmp`, optional `stdio.h` under `DECCHECK`, and project headers `dconfig.h`, `decContext.h`, and `decNumberLocal.h`.
- Assumes signal support for `raise(SIGFPE)` is available through project header inclusion.
- Shares constants, status bits, condition strings, and rounding enums with the broader decNumber API surface.
- Its exported `DECSTICKYTAB` is consumed by rounding logic in `decCommon.c` and `decBasic.c`.

## Integration Points
- Every arithmetic path that accumulates IEEE/decNumber status or needs a default context depends on this module’s semantics, even when some arithmetic files manipulate `context->status` directly.
- The preset kinds used here (`DEC_INIT_DECIMAL32`, `DEC_INIT_DECIMAL64`, `DEC_INIT_DECIMAL128`) align with the fixed-size format implementations generated from `decCommon.c`/`decBasic.c`.
- Condition-string conversion bridges external diagnostics or textual protocol layers with the internal status-bit representation.
- The endian test function provides a build/runtime sanity check for low-level word/byte macros used across the encoding-heavy decimal modules.

## Risks
- Trap behavior is process-visible: `decContextSetStatus` can raise `SIGFPE`, so callers that expect pure status accumulation must intentionally choose quiet APIs.
- The string mapping logic is manual and duplicated between trapping and quiet forms; missed updates can desynchronize recognized conditions.
- `decContextDefault` silently returns a usable context even for an invalid `kind`, surfacing the mistake only via status bits. Callers that do not inspect status may miss configuration errors.
- Endianness testing depends on compile-time `DECLITEND` matching the actual target; if that macro is wrong, many higher-level DPD word-access macros can misbehave.

## Test/Build Signals
- High-signal tests are: preset initialization for all `DEC_INIT_*` kinds, invalid-kind handling, trap vs. quiet status setting, round-trip `StatusToString` and `SetStatusFromString`, and endian self-check results under the configured target.
- The presence of `DECSTICKYTAB` and `DECPOWERS` in this module is a build signal because other compilation units rely on these globals at link time.
- `DECCHECK` builds add warning output for endian mismatches, which is useful when bringing the library to new architectures or toolchains.
