# Research: sources/coccinelle/parsing_cocci/patch_diff.mli

## Purpose
`patch_diff.mli` exposes a small API for retrieving changed-file/line information from Git diffs and revision ranges.

## Important APIs/data structures
- `type diff_info = { file_name : string; line_no : (int * int) list }`
- `getdiff : string -> diff_info list`
- `getpatchdiff : string -> string -> string -> diff_info list`
- `split : string -> string * string`

## Control flow
- The signature suggests two modes:
  current working tree diff extraction via `getdiff`,
  commit/range-based diff extraction via `getpatchdiff`,
  plus a helper to decode revision-range strings.

## Dependencies
- The type surface is self-contained except for built-in strings and lists.

## Integration points
- Callers can use the returned `diff_info` records to constrain later analysis or matching work to modified files and line spans.

## Risks
- The interface exposes raw tuples for line ranges rather than a named range type, so consumers need out-of-band knowledge that values are `(start, end_exclusive)`.

## Test/build signals
- Typechecking guarantees basic compatibility; integration tests against Git output are needed for semantic confidence.
