# Research: sources/gcc/gcc/rust/expand/rust-macro-expand.cc

## Purpose
This file is the main declarative and procedural macro expansion engine for gccrs. It matches `macro_rules!` invocations against rule matchers, substitutes captured fragments into transcribers, reparses the substituted token stream into AST fragments, and also adapts proc-macro output back into gccrs AST nodes.

## Important APIs/Data Structures
`MacroExpander` drives expansion through `expand_invoc`, `expand_decl_macro`, `expand_eager_invocations`, `try_match_rule`, `match_matcher`, `match_repetition`, `transcribe_rule`, and `parse_proc_macro_output`. It relies on `MatchedFragment`, `MatchedFragmentContainer`, and `SubstitutionScope` from the paired header to store captures, including repetition nesting. Expansion products move through `AST::Fragment`, `AST::DelimTokenTree`, `MacroInvocLexer`, and `Parser<MacroInvocLexer>`.

## Control Flow
`expand_invoc` checks recursion depth, eagerly expands nested invocations for builtins, resolves the macro definition through `Analysis::Mappings`, then dispatches to either builtin transcribers or `expand_decl_macro`. Declarative expansion first desugars doc comments in the invocation token tree, tries macro rules in order, snapshots the successful capture map, and calls `transcribe_rule`. Transcription runs `SubstituteCtx`, lexes the substituted tokens, chooses a parser based on the current expansion context, and emits an `AST::Fragment`. Repetition matching uses `match_n_matches` plus `match_repetition_skipped_metavars` to preserve zero-match metavariables.

## Dependencies
Direct dependencies include `rust-macro-substitute-ctx.h`, `rust-macro-builtins.h`, `rust-token-tree-desugar.h`, `rust-proc-macro.h`, `rust-parse.h`, `rust-cfg-strip.h`, and diagnostics support. Parser entry points such as `parse_expr`, `parse_item`, `parse_stmt`, and `parse_pattern` are central.

## Integration Points
The file consumes macro definitions resolved earlier by name resolution and stores expansion state back through `MacroExpander::set_expanded_fragment`. It bridges to builtin macros, declarative macros, and proc macros, and its output is what later AST passes and HIR lowering receive instead of raw `AST::MacroInvocation` nodes.

## Risks
Several comments document incomplete behavior: crate-wide fixed-point expansion is still skeletal, proc-macro output parsing only supports item and statement contexts, and `offset_of!` is handled through a temporary builtin hack. Matching uses parser backtracking by replaying parses and can emit duplicate-binding or unparsed-token errors in edge cases. Recursion depth is tracked manually, so mismatched push/pop logic would be fragile.

## Test/Build Signals
The file embeds references to regression cases such as `issue-4213.rs` and macro parsing behavior around trailing semicolons, repetition counts, and duplicate bindings. Diagnostics use `rust_error_at`, `rust_warning_at`, and `rust_assert`, so builds and tests should surface malformed matcher/transcriber combinations quickly.
