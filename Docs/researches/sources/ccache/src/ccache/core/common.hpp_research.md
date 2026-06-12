# Research: sources/ccache/src/ccache/core/common.hpp

## Purpose
`common.hpp` declares cross-cutting core helpers for directory creation, path relativization, diagnostics rewriting, console output filtering, and ANSI stripping.

## Important APIs/data structures
- `ensure_dir_exists`
- `make_relative_path` overloads
- `rewrite_stderr_to_absolute_paths`
- `send_to_console`
- `strip_ansi_csi_seqs`
- `get_diagnostics_path_length`
- Forward declaration of `Context`

## Control flow
- The header is declaration-only but defines a clear layering boundary: higher-level code can ask core helpers to rewrite or emit diagnostics without knowing the parsing details.
- The comments document the exact diagnostic forms recognized for path rewriting and path-length detection.

## Dependencies
- Uses filesystem paths, optionals, strings, and `string_view`.
- Keeps dependencies light by forward-declaring `Context`.

## Integration points
- Included by executable and config layers that need filesystem creation or user-output transformations.
- The comments here are effectively the interface contract for how compiler diagnostics are normalized.

## Risks
- Public comments describe nuanced behavior; stale comments would mislead maintainers because callers rely on these helpers for visible output correctness.
- The API mixes path manipulation and console I/O concerns, so misuse at call sites can conflate transformation vs emission responsibilities.

## Test/build signals
- Header changes would affect many consumers because these helpers are widely reused.
- Tests should track the documented diagnostic patterns to ensure implementation and contract stay aligned.
