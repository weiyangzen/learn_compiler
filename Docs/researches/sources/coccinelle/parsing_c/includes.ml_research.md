# Research: sources/coccinelle/parsing_c/includes.ml
## Purpose
Implements include-resolution policy for the parser, deciding whether headers should be parsed and where to find them based on parsing style, include paths, and heuristic unique-file lookup.

## Important APIs/data structures
- `parsing_style` controls inclusion policy with four modes from no includes to aggressive recursive inclusion.
- Core mutable state includes `include_headers_for_types`, `_parsing_style`, `include_path`, `relax_include_path`, `for_tests`, `extra_includes`, `unique_file_table`, and `include_table`.
- Main operational functions are `is_header`, `should_parse`, `resolve`, and `setup_unique_search`.

## Control flow
- `interpret_include_path` searches include directories, first via direct filesystem existence, then via precomputed unique-name tables, with bounded-cache memoization.
- `should_parse` decides policy based on parsing style, whether the current file is itself a header, and include locality.
- `resolve` combines local-relative lookup, relaxed test heuristics, and nonlocal include-path search to return an optional concrete filename.

## Dependencies
- Uses `Common`, `Ast_c`, `Flag_parsing_c`, `Parmap`, `Sys`, and `Filename`.
- Shells out to `find` when building unique search tables.

## Integration points
- Called by parser/include expansion code to decide both parse scope and actual header path resolution.
- Test-specific flags alter search behavior for flattened fixture layouts.

## Risks
- Resolution semantics depend heavily on mutable global settings and current working-directory assumptions.
- `setup_unique_search` uses basename-based uniqueness heuristics, which can fail in large trees with collisions.
- External `find` invocation and filesystem traversal cost can be significant or environment-dependent.

## Test/build signals
- The `.mli` exposes configuration refs and pure-ish helpers, making compile integration straightforward.
- Runtime validation depends on header-heavy corpora and test fixtures that exercise local, nonlocal, relaxed, and cached resolution paths.
