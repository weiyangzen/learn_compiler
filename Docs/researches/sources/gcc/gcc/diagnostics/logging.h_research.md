# Research: sources/gcc/gcc/diagnostics/logging.h

## Purpose
`logging.h` declares the diagnostics subsystem's ad hoc debug-logging utilities, including the logger itself, RAII indentation management, parameter logging helpers, and convenience macros for scoped logging.

## Important APIs/Data Structures
- `logging::logger` wraps an `output_file`, exposes indentation depth, and offers `log_printf`/`log_bool_return`.
- `logging::auto_inc_depth` increments logger depth on construction and decrements on destruction.
- `logging::log_function_params` incrementally formats function-call parameter lists, with helpers for strings, `location_t`, `rich_location*`, `option_id`, `kind`, and unsigned host-wide ints.
- `DIAGNOSTICS_LOG_SCOPE_PRINTF0/1/2` macros combine an initial log line with an automatic depth sentinel.

## Control Flow
Typical use is: emit a scope line through a macro, perform nested work while the RAII depth object is alive, and optionally use `log_function_params` to build a single parameter list line. `log_function_params` lazily inserts commas as each typed argument helper is called and closes the line in its destructor.

## Dependencies
The header depends on `output-file.h`, `option-id.h`, and `kinds.h`, plus declarations such as `rich_location`, `location_t`, and host-format macros provided by surrounding GCC headers.

## Integration Points
This is instrumentation infrastructure used by diagnostics contexts and sinks. It bridges internal types like `option_id` and `diagnostics::kind` into human-readable developer logs without tying the logger to higher-level formatting code.

## Risks
- The macros create a local variable named `depth_sentinel`, so call sites must avoid scope collisions.
- `log_function_params` assumes a live logger for all helper calls and will assert if internal comma handling is invoked unexpectedly.
- Because logging code references many diagnostics types, interface drift in those types can easily break instrumentation builds.

## Test/Build Signals
There are no dedicated tests here. The main signals are successful integration builds and any runtime debug sessions that rely on indentation and typed parameter rendering behaving coherently.
