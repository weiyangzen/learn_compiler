# Research: sources/gcc/libcpp/macro.cc

## Purpose

`macro.cc` is libcpp's core implementation for macro definition parsing, macro invocation detection, argument collection, token substitution, builtin macro expansion, token pasting, stringification, deferred/lazy macro materialization, and macro-expansion-aware token contexts. It is the execution engine that turns raw identifiers and `#define` bodies into post-expansion token streams while preserving enough provenance for diagnostics and tools such as `-ftrack-macro-expansion`.

## Important APIs And Data Structures

- `struct macro_arg`
  Stores one function-like macro argument in multiple representations: original tokens, expanded tokens, optional stringified token, and the parallel arrays of virtual locations for tracked expansion mode.
- `enum macro_arg_token_kind` and `struct macro_arg_token_iter`
  Abstract over iterating normal, expanded, or stringified argument tokens while optionally yielding tracked virtual locations.
- `class vaopt_state`
  Encodes the state machine for validating and deciding inclusion of `__VA_OPT__` content during both macro definition parsing and expansion. It reports `BEGIN`, `END`, `DROP`, `INCLUDE`, or `ERROR`.
- Expansion entry points
  `_cpp_get_token_no_padding`, `cpp_get_token_1`, `enter_macro_context`, `replace_args`, `expand_arg`, `paste_all_tokens`, `paste_tokens`, `builtin_macro`.
- Definition/parsing entry points
  `_cpp_create_definition`, `create_iso_definition`, `lex_expansion_token`, `parse_params`, `_cpp_new_macro`, `cpp_define_lazily`, `cpp_get_deferred_macro`, `cpp_macro_definition`.
- Context and token-buffer helpers
  `push_ptoken_context`, `_cpp_push_token_context`, `push_extended_tokens_context`, `_cpp_push_text_context`, `_cpp_pop_context`, `tokens_buff_new`, `tokens_buff_add_token`, `tokens_buff_put_token_to`, `tokens_buff_remove_last_token`.
- Builtin macro support
  `_cpp_builtin_macro_text`, `builtin_has_include`, `builtin_has_embed`, `cpp_get_date`, `cpp_quote_string`, `new_string_token`.
- Global counters shared with `line-map.cc`
  `num_expanded_macros_counter` and `num_macro_tokens_counter`.

## Control Flow

Normal token production funnels through `cpp_get_token_1`. It repeatedly chooses between lexing from the base input buffer and consuming tokens from an active macro context. When a context yields a token marked `PASTE_LEFT`, `paste_all_tokens` performs left-associative `##` folding before the token is returned. When the token is a candidate macro name, `cpp_get_token_1` checks suppression flags, lazy/deferred resolution, conditional hooks, and expansion prevention state, then hands off to `enter_macro_context`.

`enter_macro_context` branches between user-defined and builtin macros. For user macros, it optionally parses function-like arguments using `funlike_invocation_p` and `collect_args`, validates arity with `_cpp_arguments_ok`, pre-expands arguments via `expand_arg`, substitutes them into the replacement list with `replace_args`, disables recursive self-expansion, pushes one or more contexts, and records usage callbacks. For object-like macros without parameters it can push the replacement tokens directly. For builtin macros, `builtin_macro` synthesizes text such as `__FILE__`, `__LINE__`, `__DATE__`, `__has_include`, or `_Pragma`, lexes that synthetic text into tokens, and pushes it as a new context.

`replace_args` is the central expansion routine for function-like macros. It first computes the final token count after considering stringification, token pasting, argument expansion, and `__VA_OPT__`. It then allocates a token buffer, optionally allocates a macro map through `linemap_enter_macro`, and walks the replacement list token by token. Non-argument tokens are copied directly. Argument references choose between raw, expanded, or stringified forms depending on `#`/`##` context. `vaopt_state` drives dropping or preserving subranges. When tracking is enabled, each emitted token is paired with a virtual location via `linemap_add_macro_token`.

Macro definition parsing flows through `_cpp_create_definition`, which dispatches to `create_iso_definition` unless traditional mode is active. `create_iso_definition` peeks for a parameter list, parses parameters with `parse_params`, lexes replacement-list tokens with `lex_expansion_token`, rewrites parameter identifiers into `CPP_MACRO_ARG`, folds `#` into `STRINGIFY_ARG`, converts legal `##` into `PASTE_LEFT`, validates `__VA_OPT__`, and stores any extra paste tokens for faithful later reconstruction. The completed `cpp_macro` is then installed onto the hash node, with redefinition diagnostics and keyword-macro warnings as needed.

## Dependencies

- Core libcpp headers: `cpplib.h` and `internal.h` provide token definitions, reader state, callbacks, buffer management, diagnostics, hash nodes, and macro/node enums.
- `line-map.cc` integration is direct and deep: tracked expansions allocate macro maps with `linemap_enter_macro`, attach per-token virtual locations with `linemap_add_macro_token`, resolve file names and lines for builtins such as `__FILE__` and `__LINE__`, and feed global statistics counters used by `linemap_get_statistics`.
- Runtime/library support includes temporary token allocation, buffer stacks, filesystem/header lookup (`_cpp_has_header`, `_cpp_stack_embed`), time/date APIs, `alloca`, and numerous GCC utility allocation macros.
- Deferred and lazy macro behavior depends on callback hooks in `cpp_reader::cb`, such as `user_deferred_macro`, `user_lazy_macro`, `used`, `used_define`, `used_undef`, `has_attribute`, `has_builtin`, `has_feature`, and file name remapping hooks.

## Integration Points

- The lexer calls `cpp_get_token_1` to obtain post-macro-expansion tokens transparently.
- Definition handling for `#define` directives enters via `_cpp_create_definition`.
- Include-like builtin operators `__has_include` and `__has_embed` integrate with header search and embed parsing subsystems.
- Diagnostics use expansion provenance created here, but the actual storage and later resolution live in `line-map.cc`.
- Reproducible-build behaviors connect through warnings on `__DATE__`, `__TIME__`, and `__TIMESTAMP__`, and through `cpp_get_date`, which honors a fixed source-date-epoch callback.
- DWARF/debug consumers use `cpp_macro_definition` to reconstruct a stable textual macro definition.

## Risks

- The expansion engine has many interacting corner cases: recursive disabling, variadics, GNU comma-swallowing semantics, `__VA_OPT__`, `#`, `##`, deferred pragmas, and conditional expansion hooks. Small changes can break standards conformance or diagnostics.
- Token-context lifetime is manual. `push_*_context`, dynamic token buffers, virtual-location arrays, and `_cpp_pop_context` must stay balanced to avoid leaks or use-after-free bugs.
- Expansion tracking intentionally trades memory for fidelity. The `track_macro_expansion < 2` path coalesces multiple argument-derived tokens onto one macro-token index, so consumers must understand the loss of precision.
- Builtin macro synthesis reparses generated text. Any mismatch between synthesized spelling and lexer expectations can surface as internal errors.
- Definition parsing preserves unusual token-paste spellings and whitespace metadata for correctness; this is rare-path logic that is easy to regress because ordinary macros do not exercise it.

## Test/Build Signals

- The file maintains explicit statistics counters `num_expanded_macros_counter` and `num_macro_tokens_counter`, signaling that expansion volume is expected to be observable and validated elsewhere.
- Many correctness paths fail loudly with `cpp_error`, `cpp_pedwarning`, `cpp_warning`, `abort`, and `gcc_checking_assert`, which suggests checking builds and macro torture tests are important for this file.
- `location-example.txt` reflects the macro-map output shape produced when tracked expansion is enabled, so it is a useful external signal for the `linemap_enter_macro` and `replace_args` paths implemented here.
- `cpp_macro_definition` provides a stable, round-trippable reconstruction path, which is typically used by debug info emission and can expose inconsistencies between stored macro structure and textual form.
