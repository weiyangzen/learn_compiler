# Research: sources/coccinelle/parsing_c/cpp_ast_c.mli
## Purpose
Defines the public AST-level preprocessing interface for include expansion and CPP option handling.

## Important APIs/data structures
- Exposes `cpp_option`, `cpp_option_of_cmdline`, `_headers_hash`, `_hcandidates`, and `cpp_expand_include`.
- The cache tables are public, which is unusual and signals shared mutable infrastructure rather than a purely encapsulated service.

## Control flow
- Interface only; the main functional path is command-line-option normalization followed by include expansion over an `Ast_c.program`.

## Dependencies
- Depends on `Common`, `Ast_c`, `Parse_c.program2`, and `Parsing_stat.parsing_stat`.

## Integration points
- Meant for parser clients that want recursive include materialization with caching.
- The public cache tables allow external setup or reuse, especially for header-candidate discovery.

## Risks
- Exposing mutable caches makes external interference possible.
- The interface advertises only include expansion, so callers needing full preprocessing must compose other modules explicitly.

## Test/build signals
- Compile-time surface is small but shared-state-heavy.
- Runtime quality depends on include resolution, cache coherence, and parser behavior on recursively loaded headers.
