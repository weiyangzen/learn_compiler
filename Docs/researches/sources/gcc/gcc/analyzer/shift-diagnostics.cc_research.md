# Research: sources/gcc/gcc/analyzer/shift-diagnostics.cc

## Purpose
`shift-diagnostics.cc` provides the concrete warning objects used when the analyzer proves that a shift count is invalid. It is a focused diagnostic factory file rather than a control-flow or memory-model implementation.

## Important APIs and data structures
- `shift_count_negative_diagnostic` models warnings for negative shift counts.
- `shift_count_overflow_diagnostic` models warnings for shift counts greater than or equal to the precision of the shifted operand type.
- Both classes derive from `pending_diagnostic_subclass<>`, implement identity/equality, expose a controlling warning option, provide the final emitted text, and mark the source region containing the count as "interesting" for path presentation.
- `make_shift_count_negative_diagnostic` and `make_shift_count_overflow_diagnostic` are the exported factory functions declared in `region-model.h`.

## Control flow
There is very little internal control flow here. Other analyzer components detect an invalid shift, call one of the factory helpers, and receive a `pending_diagnostic` object. That object later participates in GCC's diagnostic pipeline: `emit` formats the warning text, `describe_final_event` provides the path's terminal explanation, and `mark_interesting_stuff` biases event selection toward the region that supplied the bad count value.

## Dependencies
- `region-model.h` for the exported factory declarations and access to `region`.
- `feasible-graph.h` and the pending-diagnostic infrastructure for path-sensitive warning handling.
- GCC tree nodes (`tree`) and GIMPLE assignments (`gassign`) for storing the triggering expression and constant count.

## Integration points
- The factories are declared in `region-model.h`, so callers elsewhere in the analyzer can remain decoupled from these concrete classes.
- Warning gating is tied to `OPT_Wanalyzer_shift_count_negative` and `OPT_Wanalyzer_shift_count_overflow`.
- `mark_interesting_stuff` integrates with path rendering by highlighting the region that supplied the count.

## Risks
- This file assumes the caller has already proven the count condition; it does not perform validation itself.
- Equality is based on the assignment pointer and constant tree content, so deduplication quality depends on stable upstream statement identity.
- Because the file is diagnostic-only, any mismatch between detection logic and messaging must be fixed in the caller rather than here.

## Test/build signals
- The file is analyzer-only via `ENABLE_ANALYZER`.
- It has a small, stable API surface consisting of two factories and two warning options, which makes it a likely target for focused analyzer warning regression tests.
- No local selftests or build hooks are present; success is mainly signaled by correct linkage from callers and correct diagnostic text under path-sensitive tests.
