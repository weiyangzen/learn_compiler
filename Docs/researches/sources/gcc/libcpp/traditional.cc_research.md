# Research: sources/gcc/libcpp/traditional.cc

## Purpose
`traditional.cc` implements libcpp’s traditional-mode lexer and macro expander. It scans logical lines, preserves traditional preprocessing behavior around comments and macro arguments, parses and stores traditional macro definitions, expands object-like and function-like macros, and compares macro expansions while normalizing whitespace differences.

## Important APIs/data structures
- `struct block`: packed representation for one chunk of a function-like macro replacement list, storing literal text length, following parameter index, and the text bytes.
- `struct fun_macro`: transient state while parsing a function-like macro invocation, including argument offsets in the output buffer and the invoking node/location.
- `enum ls`: lexer-state machine values such as `ls_fun_open`, `ls_fun_close`, `ls_defined`, `ls_hash`, `ls_predicate`, and `ls_answer`.
- Buffer/lexing helpers: `check_output_buffer`, `skip_macro_block_comment`, `copy_comment`, `skip_whitespace`, `lex_identifier`, `_cpp_overlay_buffer`, `_cpp_remove_overlay`.
- Main scanning/expansion entry points: `_cpp_read_logical_line_trad`, `_cpp_scan_out_logical_line`, `push_replacement_text`, `replace_args_and_push`, `recursive_macro`.
- Macro-definition path: `scan_parameters`, `save_replacement_text`, `_cpp_create_trad_definition`.
- Comparison/introspection helpers: `_cpp_replacement_text_len`, `_cpp_copy_replacement_text`, `canonicalize_text`, `_cpp_expansions_different_trad`.

## Control flow
The central runtime path is `_cpp_scan_out_logical_line`. It initializes lexer state, walks the current logical line byte by byte, processes line notes when at top-level, copies or normalizes whitespace/comments, tracks quoting, recognizes identifiers, and decides whether to expand macros based on skip/prevent-expansion state. Object-like macros are replaced immediately by pushing a text context; function-like macros transition through `ls_fun_open` and `ls_fun_close`, collect argument boundaries, and finally either invoke builtin function-like macro handling or expand user macros through `replace_args_and_push`.

Directive-like and expression-specific states are tracked inside the same scanner. `#` at true line start can trigger directive handling, `defined` changes expression lexing state, and multiline function-like argument parsing can continue across fresh physical lines. Recursion protection is asymmetric: object-like re-expansion is blocked immediately via `NODE_DISABLED`, while function-like recursion is tolerated up to a depth threshold before diagnosing an infinite-expansion pattern.

For `#define` parsing, `_cpp_create_trad_definition` detects function-like macros, captures parameters via `scan_parameters`, scans the replacement text with expansion suppressed, trims trailing whitespace, and stores the result. Function-like replacements are stored as a sequence of `block` records separating literal spans and parameter references, which later allows `replace_args_and_push` to splice actual arguments back in while re-quoting embedded quotes/backslashes when expanded inside string-literal context.

## Dependencies
- Internal headers: `config.h`, `system.h`, `cpplib.h`, `internal.h`.
- Relies on the broader libcpp runtime for buffers, contexts, line tables, diagnostics, identifier lookup, builtin macro text, macro allocation, directive handling, and parameter bookkeeping.
- Uses many macros and helper predicates provided elsewhere, including `is_nvspace`, `is_numchar`, `is_idstart`, `CPP_OPTION`, `CUR`, `RLIMIT`, and `NODE_NAME`.

## Integration points
- Traditional preprocessing mode entry points are used by the main preprocessor when non-ISO compatibility behavior is requested.
- Interacts directly with the shared identifier hash table (`ht_lookup`), macro context stack (`_cpp_push_text_context`, `_cpp_pop_context`), diagnostics, and directive processing.
- Builtin macro support bridges traditional scanning with ISO-style builtin evaluators by preprocessing builtin arguments and then calling `_cpp_builtin_macro_text`.

## Risks
- The scanner mixes lexing, output buffering, macro expansion, comment copying, directive detection, and expression handling in one state machine, making regressions easy when touching any branch.
- Traditional recursion handling is heuristic for function-like macros: depth greater than 20 is treated as recursion, which may reject pathological-but-finite cases or still allow expensive expansions.
- String-context argument substitution in `replace_args_and_push` performs extra escaping rules that are subtle and easy to desynchronize from GCC compatibility expectations.
- Behavior around comments, whitespace preservation, and directives is explicitly mode-sensitive (`-C`, `-CC`, in-directive, skipping), so option interactions are a large compatibility surface.

## Test/build signals
- Success is visible through correct traditional-mode output lines, macro expansion behavior, and diagnostics such as unterminated comments, syntax errors in parameter lists, and recursive macro errors.
- Important regression signals include mismatched whitespace preservation, wrong argument splitting across lines, builtin function-like macro behavior diverging from ISO mode, and false positives/negatives in `_cpp_expansions_different_trad`.
- The exported helpers `_cpp_replacement_text_len` and `_cpp_copy_replacement_text` also support tests that inspect stored macro bodies without executing full expansion.
