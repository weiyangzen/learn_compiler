# Research: sources/gcc/gcc/rust/expand/rust-macro-substitute-ctx.cc

## Purpose
This file implements metavariable substitution for declarative macro transcribers. It turns a matched macro rule plus captured fragments into a new token sequence by expanding `$var`, `$crate`, and repetition forms.

## Important APIs/Data Structures
The core methods are `substitute_dollar_crate`, `substitute_metavar`, `check_repetition_amount`, `substitute_repetition`, `substitute_token`, and `substitute_tokens`. The class works over the original invocation token vector, the transcriber token vector, a map of fragment names to `MatchedFragmentContainer*`, the defining `AST::MacroRulesDefinition`, and the invocation origin location.

## Control Flow
`substitute_tokens` scans the transcriber token list. Non-dollar tokens are cloned directly. On `$`, it calls `substitute_token`, which either expands a named metavariable or detects a repetition beginning with `(`. Simple metavariables clone the captured invocation-token slice back into the output. Repetitions first validate that all referenced repeating captures agree on repetition count, then build per-iteration submaps so inner expansion sees one fragment instance per metavariable. `$crate` is special-cased to either `crate` or `::<defining_crate_name>` based on `Analysis::Mappings`.

## Dependencies
The code uses `Analysis::Mappings` from `rust-hir-map.h`, token helpers from `rust-token.h`, and `input.h` for diagnostics/location support.

## Integration Points
`MacroExpander::transcribe_rule` constructs this context immediately before reparsing substituted tokens. Correct behavior here determines whether matched declarative macros produce syntactically valid AST fragments in later parser and lowering stages.

## Risks
The implementation reports errors for repeating metavariables used at the wrong depth, mismatched repetition counts, and unknown metavariables inside repetitions. It still contains a FIXME about verifying all subsequent fragments against the first repetition count. Repetition parsing assumes a validated transcriber shape and manually searches for the matching `)`; malformed upstream token trees would be dangerous.

## Test/Build Signals
Comments reference regression coverage such as `macro-issue1224.rs`. Repetition-heavy `macro_rules!` tests, `$crate` hygiene tests, and mixed optional/variadic fragment tests are the main build signals for this file.
