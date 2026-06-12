# Research: sources/gcc/gcc/rust/parse/rust-parse-impl-macro.hxx

## Purpose
`rust-parse-impl-macro.hxx` implements parsing for Rust macro invocations, macro rules, macro matchers, fragment specifiers, and repetition syntax inside the templated parser.

## Important APIs/Data Structures
- Main parser members are `parse_macro_invocation_semi`, `parse_macro_invocation`, `parse_macro_rule`, `parse_macro_matcher`, `parse_macro_match`, `parse_macro_match_fragment`, `parse_macro_match_repetition`, and `parse_macro_invocation_partial`.
- The file constructs `AST::MacroInvocation`, `AST::MacroInvocData`, `AST::DelimTokenTree`, `AST::MacroRule`, `AST::MacroMatcher`, `AST::MacroMatchFragment`, `AST::MacroMatchRepetition`, `AST::MacroTranscriber`, and generic `AST::TokenTree` / `AST::Token` nodes.
- It relies on delimiter enums such as `AST::DelimType` and repetition operators such as `AST::MacroMatchRepetition::MacroRepOp`.
- It uses parser helpers like `parse_simple_path`, `parse_delim_token_tree`, `parse_token_tree`, and `is_match_compatible`.

## Control Flow
- `parse_macro_invocation_semi` parses an item-position macro invocation by reading a simple path, `!`, and a delimited token-tree body, then conditionally requiring a trailing semicolon for non-curly delimiters.
- `parse_macro_invocation` is the expression/pattern-position variant: it parses a simple path, `!`, and a delimited token tree, then wraps them in `AST::MacroInvocation::Regular`.
- `parse_macro_rule` parses a matcher, then `=>`, then a transcriber token tree.
- `parse_macro_matcher` first determines the opening delimiter type, then loops through contained macro matches until the corresponding closing delimiter. It tracks `last_matches` to enforce follow-set compatibility across adjacent matches, with special handling for zeroable repetitions.
- `parse_macro_match` dispatches among nested matchers, `$ident:frag` fragments, `$(...)*`-style repetitions, or raw token nodes.
- `parse_macro_match_fragment` parses `$` plus identifier or `_`, then `:`, then a fragment-spec identifier resolved through `AST::MacroFragSpec::get_frag_spec_from_str`.
- `parse_macro_match_repetition` parses the repeated matcher list, optional separator token, and repetition operator `*`, `+`, or `?`, rejecting separators with `?`.
- `parse_macro_invocation_partial` finishes a macro invocation when path parsing has already happened in expression parsing and converts `AST::PathInExpression` back into a required `AST::SimplePath`.

## Dependencies
- Includes `rust-parse.h`.
- Depends heavily on AST macro node types and parser utilities for delimiter matching, token-tree parsing, and token compatibility checks.
- Uses diagnostics through `add_error` and debug tracing through `rust_debug`.

## Integration Points
- Expression and pattern parsing both call into this file when they encounter `path!`.
- Macro-rule parsing here feeds the AST representation that later macro expansion logic would consume.
- The explicit `Parser<MacroInvocLexer>` instantiation in `rust-parse-impl-macro.cc` ensures these template members are available for macro token sources too.

## Risks
- Delimiter handling is duplicated in several routines and depends on manual matching logic, so inconsistencies can create subtle parse errors.
- `parse_macro_invocation_partial` fails if the already parsed expression path cannot be reinterpreted as a `SimplePath`, which ties expression-path shape directly to macro parsing assumptions.
- The matcher compatibility logic uses raw pointers into the `matches` vector; it is safe within the local loop but requires care if refactored.
- Error recovery is shallow in many branches, with multiple comments indicating undecided skip/recovery strategy.

## Test/Build Signals
- No direct selftests are embedded here.
- Build success depends on the macro AST classes, token-tree parsers, and compatibility helpers all matching the parser's expectations.
- Important regression signals would cover delimited macro bodies, missing semicolons for non-curly item macros, nested matchers, fragment spec validation, repetition separators, and `path!` parsing after expression-path disambiguation.
