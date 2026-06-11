# Research: sources/binutils-gdb/libdecnumber/decContext.h

Source group: `group-000519-439e864dd418`
Grouped report: `Docs/researches/groups/group-000519-439e864dd418_research.md`

## `sources/binutils-gdb/libdecnumber/decContext.h`
- Purpose: defines `decContext`, the central execution context for decNumber operations: precision, exponent bounds, rounding mode, traps, and sticky status flags.
- Important symbols/config: `enum rounding`; `struct decContext`; range macros like `DEC_MAX_DIGITS`, `DEC_MIN_EMIN`; status/trap flags such as `DEC_Inexact`, `DEC_Overflow`, `DEC_Invalid_operation`; grouped masks like `DEC_Errors`, `DEC_Information`; init presets `DEC_INIT_DECIMAL32/64/128`.
- Configuration switches: `DECEXTFLAG` changes status-flag layout between extended and IEEE-only mode; `DECSUBSET` conditionally adds subset arithmetic support and `extended`/`DEC_Lost_digits`.
- Dependencies: `gstdint.h`, `stdio.h`, `signal.h`, and `decContextSymbols.h`; function declarations imply a companion implementation elsewhere.
- Integration role: shared public ABI surface for all decimal types and arithmetic helpers; every operation that signals, rounds, clamps, or checks exponent limits depends on this contract.
- Risks: compile-time flag mismatches across translation units would change struct layout/flag values; comments note callers must keep fields valid, so malformed user-initialized contexts can silently break semantics.
- Study notes: distinguish `status` from `traps`; study grouped masks to understand which conditions are informational vs error-producing; note this header treats fixed-size decimal formats as still context-driven for generic helpers.
