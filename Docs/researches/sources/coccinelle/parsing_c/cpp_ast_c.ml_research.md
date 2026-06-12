# Research: sources/coccinelle/parsing_c/cpp_ast_c.ml
## Purpose
Implements AST-level preprocessing support focused on include expansion and CPP option handling, allowing parsed programs to embed recursively parsed include contents without folding all preprocessing into the lexer/parser.

## Important APIs/data structures
- `cpp_option` models `-I` and `-D` options; `cpp_option_of_cmdline` converts raw command-line fragments.
- `_hcandidates` caches basename-based header candidates and `_headers_hash` caches parsed header ASTs/statistics.
- `cpp_expand_include` and `cpp_expand_include2` are the primary operational APIs.

## Control flow
- Option helpers split include directories from macro definitions.
- Header resolution tries direct path lookup first (`find_header_file1`), then basename candidate lookup (`find_header_file2`), then wraps this in `find_header_file`.
- Include expansion traverses the AST, rewrites `Include` nodes with `i_content = Some (file, ast')` when exactly one header is found, tracks already included files, optionally enforces depth limits, and uses cached parsing for headers.

## Dependencies
- Uses `Common`, `Ast_c`, `Visitor_c`, `Flag_parsing_c`, `Parse_c`, and filesystem queries via `Sys`/`Filename`.
- Caching depends on `Parsing_stat.parsing_stat` through `Parse_c.parse_c_and_cpp`.

## Integration points
- Operates after parsing and before analyses that want include bodies materialized in the AST.
- Honors parser verbosity flags and can leverage external candidate tables through the public `_hcandidates`.

## Risks
- Include expansion is intentionally partial: weird includes, ambiguous matches, and missing files are logged and left untouched.
- Global caches and `already_included` suppression trade correctness details for performance; repeated includes with context-sensitive effects are not represented distinctly.
- The stubbed `cpp_expand_macro_expr` indicates the AST-level macro story is incomplete in this module.

## Test/build signals
- The `.mli` exposes caches and include-expansion API directly, so compile compatibility matters.
- Debug tracing and cache-threshold logic suggest validation via large include-heavy corpora where repeated parsing cost matters.
