# Research: sources/bison/src/scan-code.l

Purpose
- Implements the Flex scanner that translates embedded semantic actions and other code snippets, converting Bison escapes like `$$`, `$n`, `@n`, and named references into internal M4 macros while preserving source locations and issuing diagnostics.

Important APIs/Data Structures
- Defines the scanner behind `code_props_translate_code` and exposes `code_props_*_init`, `code_scanner_init`, `code_scanner_free`, and `code_scanner_last_string_free`.
- Maintains `max_left_semantic_context`, `obstack_for_actions`, `last_string`, `untyped_var_seen`, and a `variant` table used for named-reference disambiguation.
- Uses lexical states for comments, strings, character literals, rule actions, and symbol actions.

Control Flow
- `translate_action` scans the `code_props->code` string in one of three contexts: plain code, symbol action, or rule action.
- Raw text is copied with M4 escaping, while `$...` and `@...` patterns dispatch to `handle_action_dollar` and `handle_action_at`.
- `parse_ref` resolves positional, named, bracketed, and LHS references, detects ambiguity or invisibility from midrule actions, and emits detailed subdiagnostics from the collected `variant` candidates.
- `handle_action_dollar` emits `b4_lhs_value` or `b4_rhs_value` forms, tracks missing type declarations, marks semantic values as used, and updates `max_left_semantic_context` for `$0`, `$-1`, and similar references.
- `handle_action_at` similarly maps location references to `b4_lhs_location` or `b4_rhs_location` and forces `%locations` on when needed.

Dependencies
- Includes `complain.h`, `getargs.h`, `muscle-tab.h`, `reader.h`, `scan-code.h`, and `symlist.h`.
- Uses shared scanner helpers from `flex-scanner.h` and shared obstack escaping from `system.h`.

Integration Points
- Central to semantic-action lowering: parser generation later consumes the emitted `b4_*` macro invocations rather than raw user code.
- Updates `symbol_list` action metadata and interacts with grammar-wide flags such as `union_seen`, `tag_seen`, and `%define api.value.automove`.
- Named references and midrule semantics connect this scanner tightly to the grammar structure in `symbol_list`.

Risks
- The implementation is heavily context-sensitive, so subtle grammar-model inconsistencies can surface here as misleading or ambiguous reference errors.
- Uses scanner-global mutable state and file-static buffers, so it is not reentrant.
- Because it rewrites source text into M4 fragments, escaping bugs can become code-generation bugs rather than local scanner failures.

Test/Build Signals
- Build requires Flex generation plus the helper scanner macros expected from `flex-scanner.h`.
- Strong regression coverage should include positional and named references, midrule visibility, explicit types, `%locations` activation, comment/string preservation, and ambiguity diagnostics.
