# Research: sources/coccinelle/parsing_cocci/git_grep.mli

## Purpose
This interface exposes the Git-backed file-filtering adapter used during semantic-patch preselection.

## Important APIs/data structures
- `interpret : string -> string list -> string -> string list option`: takes a root directory, a list of query words/clauses, and a suffix/pathspec string, and returns an optional list of matching files.

## Control flow
The signature implies a simple request/response backend:
1. caller builds query fragments,
2. caller supplies repository root and pathspec suffixes,
3. backend either returns a file list or `None` if unusable.

## Dependencies
- No explicit dependencies in the interface beyond core OCaml types.

## Integration points
- Slot-compatible with other scanner backends because it returns `string list option`.
- The separate `suffixes` argument suggests central scanner orchestration composes path restrictions outside this module.

## Risks
- The lack of a richer error type means callers cannot distinguish “backend failure” from “backend intentionally unavailable” except by convention.
- Because the interface uses raw strings, query escaping and pathspec correctness are entirely the caller’s responsibility.

## Test/build signals
- The interface is minimal and stable; compile-time checking enforces the single exported contract.
- Runtime validation must come from higher-level scanner integration tests rather than this signature alone.
