# Research: sources/ccache/src/ccache/depfile.hpp
## Purpose
Declares depfile parsing and rewriting helpers used to normalize compiler-generated dependency output.

## Important APIs/Data Structures
- `escape_filename`
- `rewrite_source_paths`
- `make_paths_relative_in_output_dep`
- `tokenize`
- `untokenize`

## Control Flow
- The header exposes a tokenization API where `":"` marks target/dependency boundaries and empty strings mark end-of-entry delimiters.

## Dependencies
- Depends on `Context`, `tl::expected`, optionals, strings, and vectors.

## Integration Points
- Called by compile-result handling code and other depfile consumers needing structural manipulation instead of raw text replacement.

## Risks
- The public token contract means callers can build transformed depfiles manually, but they must respect the special sentinel tokens.

## Test/Build Signals
- Explicit comments about token semantics suggest standalone parser/round-trip tests are feasible and likely valuable.
