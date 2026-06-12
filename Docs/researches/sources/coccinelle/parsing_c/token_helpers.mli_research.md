# Research: sources/coccinelle/parsing_c/token_helpers.mli

## Purpose
`token_helpers.mli` defines the public utility surface for classifying, matching, and inspecting `Parser_c.token` values.

## Important APIs/data structures
- Predicate exports for whitespace/comments, CPP directives, statement starts, binary operators, parenthesis-bearing forms, EOF/EOM, and identifier-like tokens.
- Three list-pattern matchers for simple `if/else` and CPP `ifdef` structures.
- Metadata access/visitor exports: `info_of_tok`, `visitor_info_of_tok`, line/column/string/file helpers, origin/expanded/fake checks.
- `filter_out_escaped_newline` for CPP token-stream cleanup.

## Control flow
- No executable control flow exists in the interface.
- The grouping of exports reflects the implementation’s three roles:
  - lexical classification;
  - simple structural matching;
  - metadata extraction and rewriting.

## Dependencies
- `Parser_c`
- `Ast_c`
- `Common`

## Integration points
- Serves as shared infrastructure for parser hacks, fuzzy token views, diagnostics, and token-position manipulation.
- Any caller that wants parser-token introspection without depending on token-constructor details can use this API.

## Risks
- The interface is broad and closely tied to the parser token vocabulary.
- Several exports return raw token lists/options rather than a richer typed structure, so callers must interpret results carefully.

## Test/build signals
- Interface/implementation checking is the direct signal.
- Exhaustive implementation matching against `Parser_c.token` provides strong compile-time coverage when the parser token set changes.
