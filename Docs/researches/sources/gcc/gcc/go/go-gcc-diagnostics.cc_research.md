# Research: sources/gcc/gcc/go/go-gcc-diagnostics.cc

## Purpose
This file adapts the Go frontend's diagnostics interface onto GCC's native diagnostic routines. It lets the frontend report errors, warnings, fatal errors, notes, and quote style using `Location` objects defined in the GCC-backed implementation.

## Important APIs/Data Structures
- `go_be_error_at`, `go_be_warning_at`, `go_be_fatal_error`, `go_be_inform`.
- `go_be_get_quotechars`.
- `Location` to `location_t` conversion via `location.gcc_location()`.

## Control Flow
Each function is a thin wrapper: it extracts the GCC location from the frontend `Location`, then forwards the formatted message to `error_at`, `warning_at`, `fatal_error`, or `inform`. `go_be_get_quotechars` returns GCC's current `open_quote` and `close_quote` strings.

## Dependencies
It includes `go-system.h` and `go-diagnostics.h`, and depends on GCC diagnostic APIs from `diagnostic-core.h` via `go-system.h`.

## Integration Points
This file is part of the bridge layer used by the Go frontend proper to emit diagnostics through GCC's reporting system while retaining its own `Location` abstraction.

## Risks
The wrappers are simple, but they assume the `Location` objects were produced by the GCC-backed linemap implementation. If locations from another backend leak in, diagnostic positions could be meaningless.

## Test/Build Signals
Compile signals are minimal. Functional coverage comes from frontend parsing and semantic-error tests that verify location formatting, warning options, fatal behavior, and quote characters in diagnostics.
