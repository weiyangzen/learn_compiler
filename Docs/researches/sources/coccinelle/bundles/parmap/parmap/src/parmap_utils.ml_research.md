# Research: sources/coccinelle/bundles/parmap/parmap/src/parmap_utils.ml

## Purpose
Provides small utility functions used by Parmap internals for logging, tail-recursive list operations, range creation, and temporary file descriptor creation.

## Important APIs/Data Structures
- `log_error` writes tagged diagnostics via `Format.eprintf`.
- Tail-recursive list helpers: `append_tr`, `concat_tr`, `fold_right`.
- `range` builds integer intervals.
- `tempfd` creates and unlinks a temporary file for mmap-style use.

## Control Flow
The functions are independent helpers. `fold_right` uses a hybrid recursive/tail-recursive strategy to avoid stack overflows on long lists, and `tempfd` ensures cleanup by unlinking the temporary path even on exceptions.

## Dependencies
Uses `Printf`, `Format`, `List`, `Filename`, and `Unix`.

## Integration Points
These helpers likely support Parmap's scheduling logic and its shared-memory temp-file allocation, while also centralizing consistent error output.

## Risks
`range` normalizes endpoints with `min`/`max`, so callers do not get directional ranges. `tempfd` relies on filesystem semantics and can still fail under restrictive environments.

## Test/Build Signals
No dedicated tests are in this file, but long-list behavior and mmap-backed workflows in the wider library indirectly validate these helpers.
