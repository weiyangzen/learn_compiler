# Research: sources/gcc/libcpp/directives.cc

## Purpose

This file is the main directive engine for `libcpp`. It recognizes preprocessing directives, validates syntax, routes each directive to the correct handler, manages conditional-compilation state, implements pragma registration and dispatch, and exposes helper entry points used by command-line `-D/-U/-A` processing and `_Pragma` expansion.

## Important APIs/Data Structures

- Core directive metadata:
  - `struct directive`: maps directive name to handler, origin standard, and behavior flags.
  - `dtable[]`: static directive dispatch table for `#define`, `#include`, `#if`, `#pragma`, `#embed`, legacy assertion directives, and more.
  - `directive_names[]`: correction/suggestion list for misspelled directives.
- Conditional state:
  - `struct if_stack`: tracks nested `#if`/`#ifdef`/`#ifndef` groups, skip state, originating line, and multiple-include optimization candidates.
- Pragma registry:
  - `struct pragma_entry`: linked structure for pragma namespaces, handlers, deferred pragma IDs, and expansion policy.
- Exported or externally relevant entry points:
  - `_cpp_handle_directive`
  - `_cpp_parse_embed_params`
  - `_cpp_do__Pragma`
  - `_cpp_do_file_change`
  - `_cpp_init_internal_pragmas`
  - `_cpp_init_directives`
  - `cpp_register_pragma`
  - `cpp_register_deferred_pragma`
  - `cpp_define`, `cpp_define_unused`, `cpp_define_formatted`, `cpp_define_formatted_unused`
  - `_cpp_define_builtin`, `cpp_undef`, `cpp_assert`, `cpp_unassert`, `cpp_undef_all`
  - `cpp_get_options`, `cpp_get_callbacks`, `cpp_set_callbacks`, `cpp_get_deps`
  - `cpp_push_buffer`, `_cpp_pop_buffer`, `_cpp_bracket_include`

## Control Flow

The main runtime path is `_cpp_handle_directive`:

1. Enter directive mode with `start_directive`, which records line context and disables normal token handling assumptions.
2. Lex the directive name after `#`.
3. Resolve it against `dtable` or treat `# <number>` as a linemarker.
4. Apply policy checks:
   - preprocessed/directives-only mode handling
   - pedantic/traditional/deprecated diagnostics
   - skipping behavior inside failed conditionals
5. Install the chosen directive in `pfile->directive` and, in traditional mode, normalize the line with `prepare_directive_trad`.
6. Invoke the directive-specific handler.
7. Clean up state with `end_directive`, possibly discarding remaining tokens on the line.

Key handler families:

- Macro directives:
  - `do_define` validates the macro name, delegates definition creation to `_cpp_create_definition`, triggers callbacks, and tracks header-guard heuristics.
  - `do_undef` validates names, warns on keyword/builtin cases, runs callbacks, and frees definitions when present.
- Include-like directives:
  - `parse_include` accepts `"file"` and `<file>` forms, optionally preserving trailing comments.
  - `do_include_common` validates depth, invokes the include callback, and delegates stack changes to `_cpp_stack_include`.
  - `do_embed` reuses include-style filename parsing, then parses C23/GNU embed parameters and delegates payload stacking to `_cpp_stack_embed`.
- Conditional directives:
  - `do_ifdef`, `do_ifndef`, and `do_if` compute whether the following group should be skipped and push state with `push_conditional`.
  - `do_else`, `do_elif`, and `do_endif` update `if_stack` state, diagnose malformed nesting, and manage skip toggling without losing origin information.
- Pragma directives:
  - `do_pragma` looks up namespace and pragma names in the linked registry, either calling an internal handler immediately or synthesizing a deferred `CPP_PRAGMA` token.
  - internal handlers implement `once`, `push_macro`, `pop_macro`, `GCC poison`, `GCC system_header`, `GCC dependency`, `GCC warning`, and `GCC error`.
- `_Pragma`:
  - `_cpp_do__Pragma` parses the parenthesized string literal.
  - `destringize_and_run` creates a temporary token/buffer context, re-runs the text through `do_pragma`, then injects either a deferred pragma token stream or a padding token back into the caller’s context.

The file also contains command-line directive shims (`run_directive`, `cpp_define`, `cpp_undef`, `cpp_assert`, `cpp_unassert`) so command-line options reuse normal directive parsing instead of maintaining separate parsers.

## Dependencies

- Internal `libcpp` runtime state through `cpp_reader`, `cpp_buffer`, `cpp_context`, token runs, line maps, callback tables, and option macros from `cpplib.h` and `internal.h`.
- Macro subsystem helpers such as `_cpp_create_definition`, `_cpp_free_definition`, `_cpp_defined_macro_p`, `_cpp_warn_if_unused_macro`, `_cpp_mark_macro_used`, `_cpp_maybe_notify_macro_use`.
- Lexer/token helpers such as `_cpp_lex_token`, `cpp_get_token`, `cpp_get_token_with_location`, `_cpp_backup_tokens`, `_cpp_push_token_context`, `_cpp_clean_line`.
- File/include machinery such as `_cpp_stack_include`, `_cpp_stack_embed`, `_cpp_pop_file_buffer`, `_cpp_fake_include`, `_cpp_mark_file_once_only`, `_cpp_compare_file_date`.
- Line-map and location services via `line_maps`, `linemap_add`, `linemap_line_start`, and callback-mediated file/line change propagation.
- Dependency tracking via `mkdeps` and `deps_init`.

## Integration Points

- This file is the bridge between the lexer and higher-level preprocessor semantics: once `#` is seen, control transfers here.
- Front ends integrate through callbacks:
  - `diagnostic`
  - `include`
  - `define`
  - `undef`
  - `used`
  - `ident`
  - `file_change`
  - `line_change`
  - `def_pragma`
- Command-line options like `-D`, `-U`, `-A`, and built-in macro initialization reuse the same handlers through `run_directive`.
- Multiple-include optimization state is threaded through `if_stack` and `mi_*` fields, so directive parsing directly affects header-skipping behavior elsewhere in `libcpp`.
- Deferred pragmas are reified as `CPP_PRAGMA` tokens, allowing later consumers to process them as part of the normal token stream.

## Risks

- This file centralizes a large amount of mutable parser state (`in_directive`, `prevent_expansion`, `skipping`, `keep_tokens`, `in_deferred_pragma`, `angled_headers`); state-restoration bugs can cascade into unrelated lexing failures.
- `_Pragma` handling is explicitly described as a kludge: it swaps buffer/context state mid-expansion, so lifetime and location bugs are plausible.
- Directive semantics are mode-sensitive across traditional C, preprocessed input, directives-only mode, C23/C++23 feature gates, and Objective-C. Regressions can hide in one mode while tests in another still pass.
- `#embed` adds deeply nested token and parameter parsing, including preprocessed-source special cases and saved token sequences. That raises both correctness and memory-management risk.
- Pragma registration uses linked namespace trees and ICE diagnostics for misuse; duplicate or mismatched registrations fail late at runtime rather than at compile time.

## Test/Build Signals

- Build-time signals in this file are mostly API surface signals: it exports directive, pragma, buffer, and option/callback entry points that other libcpp components must link against successfully.
- Behavioral test signals visible from the implementation:
  - invalid directive spellings can produce suggestion-based fix-its
  - include depth overflow is diagnosed explicitly
  - malformed conditionals, missing `#endif`, and bad pragma syntax all have dedicated diagnostics
  - `_Pragma`, `#pragma once`, `push_macro`/`pop_macro`, `#embed`, and assertion directives each have specialized parsing paths worth targeted regression tests
  - `_cpp_pop_buffer` emits unterminated-conditional diagnostics, so end-of-file stack cleanup is a critical signal
- The file contains several internal `CPP_DL_ICE` paths; hitting them in tests would indicate broken internal registration or parser invariants rather than user syntax errors.
