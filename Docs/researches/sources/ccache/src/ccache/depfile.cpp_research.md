# Research: sources/ccache/src/ccache/depfile.cpp
## Purpose
Handles Makefile-style dependency file rewriting, primarily converting absolute source paths to relative ones and tokenizing/untokenizing depfile syntax safely.

## Important APIs/Data Structures
- `escape_filename`, `rewrite_source_paths`, `make_paths_relative_in_output_dep`, `tokenize`, and `untokenize`.
- Tokenization uses `":"` as a separator token and `""` as an end-of-entry marker.

## Control Flow
- `make_paths_relative_in_output_dep` bails out if no base dirs are configured, otherwise reads the output depfile, attempts rewriting, and writes back only if content changed.
- `rewrite_source_paths` tokenizes depfile text, skips the first token (output object), rewrites dependency paths via `core::make_relative_path`, and reconstructs the file if anything changed.
- `tokenize` implements a custom Makefile-aware parser with explicit Windows drive-letter heuristics and line-continuation handling.

## Dependencies
- Depends on `Context`, `core::make_relative_path`, file I/O helpers, tokenizer/string/path utilities, and filesystem helpers.

## Integration Points
- Used after compiler execution when dependency output needs path normalization for reproducible cache behavior across different absolute roots.
- `ResultRetriever` has separate logic for dependency-target rewriting; together they cover both stored and freshly produced depfiles.

## Risks
- The parser is intentionally “not perfect” and relies on specific GNU Make path heuristics, especially on Windows; unusual depfile syntax may not round-trip cleanly.
- Only non-first tokens are rewritten, which preserves the target path but assumes depfile structure follows expected target/prerequisite ordering.

## Test/Build Signals
- The long inline comment documents Windows edge cases explicitly, which is a strong sign that cross-platform depfile tokenization has dedicated tests.
