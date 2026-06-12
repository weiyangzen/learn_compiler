# Research: sources/gcc/gcc/diagnostics/selftest-context.cc

## Purpose
`selftest-context.cc` implements a diagnostics-specific testing context that captures and normalizes emitted diagnostics for selftests. It hides unstable details like temporary filenames and exposes helpers for emitting and inspecting formatted source-locus output.

## Important APIs/Data Structures
- `diagnostics::selftest::test_context`: concrete subclass of `diagnostics::context`.
- Constructor: initializes diagnostics, disables color, enables source printing, sets defaults such as label visibility, span callback, margin width, and flush behavior.
- `start_span_cb`: replaces the real filename with `"FILENAME"` before delegating to the normal span printer.
- `report(...)`: variadic helper that brackets `diagnostic_impl` with `begin_group()` and `end_group()`.
- `test_show_locus(rich_location &)`: renders source annotations into the reference printer buffer and returns its text.

## Control Flow
- All code is compiled only under `#if CHECKING_P`.
- Construction calls `diagnostic_initialize`, configures source-printing options, and turns off printer flushing so tests can inspect buffers.
- `report` sets up a `va_list`, emits a grouped diagnostic through `diagnostic_impl`, and finalizes the group before returning the result.
- `test_show_locus` creates a `source_print_policy`, prints into the shared reference printer, and returns the formatted buffer.

## Dependencies
- Includes `diagnostics/sink.h`, `selftest.h`, and the paired header.
- Uses general diagnostics runtime pieces such as `diagnostic_initialize`, `diagnostic_finish`, `source_print_policy`, `pretty_printer`, and `expanded_location`.

## Integration Points
- Supports selftests in this diagnostics subset, especially source-printing and path-formatting tests.
- `start_span_cb` normalizes output so DejaGnu-style text comparisons do not depend on temporary file names.
- The class directly exercises the same grouping and source-printing infrastructure used by production sinks.

## Risks
- The helper reuses the reference printer buffer; callers must manage buffer state if they chain multiple inspections.
- Tests rely on exact formatting defaults such as width and margin, so unrelated formatting changes can cause broad selftest churn.
- Because all code is `CHECKING_P`-guarded, production builds provide no coverage for this behavior.

## Test/Build Signals
- This file is itself test infrastructure.
- Guarding with `CHECKING_P` is the main build signal: these facilities disappear from production configurations.
- Assertions like `gcc_assert(pp)` indicate failures should surface early in checked builds.
