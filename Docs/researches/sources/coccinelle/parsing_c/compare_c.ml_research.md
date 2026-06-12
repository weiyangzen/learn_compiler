# Research: sources/coccinelle/parsing_c/compare_c.ml
## Purpose
Compares parsed C outputs at token granularity, normalizing expected differences such as comments, CVS keyword substitution, and parser-not-correctly zones to support regression testing of transformations and reparsing.

## Important APIs/data structures
- `compare_result` classifies outcomes as `Correct`, generic problem, problem confined to unparsed regions, or known/expected problem.
- `compare_default`, `compare_to_original`, and `exact_compare` are the public entry points.
- Helpers such as `normal_form_token`, `is_normal_space_or_comment`, `get_diff`, and `compare_result_to_string` implement normalization and reporting.

## Control flow
- Parsing path uses `Parse_c.parse_c_and_cpp` for both files, with include-path hacks for generated files in `/tmp`.
- Token comparison strips ignorable spacing/comments, normalizes selected tokens and `#ifdef` payloads, then walks token streams pairwise to find the first semantic mismatch.
- File-level diff output is computed separately using external `diff`, and the final result combines parser-aware classification with text diff lines.

## Dependencies
- Depends on `Common`, `Ast_c`, `Parse_c`, `Parser_c`, `Token_helpers`, `Includes`, `Flag_parsing_c`, `Str`, and `Dumper`.
- Shells out to the system `diff` command for human-readable output.

## Integration points
- Supports parser/transformation regression checks against expected `.res` files or original source.
- Honors global include-style settings and context-line settings through `Includes` and `Flag_parsing_c.diff_lines`.

## Risks
- Classification depends on parser output shape and `NotParsedCorrectly` segmentation, so parser changes can alter comparison semantics.
- External `diff` availability and quoting assumptions are environmental dependencies.
- Equality is token-based with selected normalization; some structural or whitespace-sensitive differences are intentionally hidden unless `exact_compare` is used.

## Test/build signals
- Public functions and result pretty-printers make this a test harness utility rather than production parser logic.
- The use of `/tmp` include-path rewriting and parser invocations is a strong signal that failures here surface during corpus/regression testing.
