# Research: sources/gcc/gcc/rust/ast/rust-macro.h

## Purpose
`rust-macro.h` defines the Rust macro-facing AST surface for GCC. It covers macro fragment specifiers, matcher/transcriber/rule structures, macro definitions, macro invocations that can masquerade as multiple syntactic categories, metadata/attribute items, and the lightweight attribute parser used to turn token trees into `MetaItem` nodes.

## Important APIs/data structures
- `MacroFragSpec` maps textual fragment names like `expr`, `pat`, `ty`, and `vis` into a typed enum and exposes follow-set restriction helpers used by parser or matcher validation.
- `MacroMatchFragment`, `MacroMatchRepetition`, and `MacroMatcher` are the pattern side of macro-by-example matching. Repetition stores nested matches, repetition operator, optional separator token, and location.
- `MacroTranscriber` and `MacroRule` pair a matcher with replacement token trees.
- `MacroRulesDefinition` represents both classic `macro_rules!` and declarative macro 2.0 definitions. It stores either explicit rules or a builtin transcriber callback plus a boolean `is_builtin_rule`.
- `MacroInvocation` is the key sum-type node. It inherits from `TypeNoBounds`, `Pattern`, `Item`, `TraitItem`, `ExternalItem`, and `ExprWithoutBlock`, letting the same parsed invocation survive until expansion resolves which grammar slot it fills.
- `MetaItemPath`, `MetaItemSeq`, `MetaWord`, `MetaNameValueStr`, `MetaListPaths`, and `MetaListNameValueStr` model attribute/meta syntax after token parsing.
- `AttributeParser` owns a `MacroInvocLexer` and `Parser<MacroInvocLexer>` to parse token streams into meta items.

## Control flow
- Fragment spec parsing is string-driven through `MacroFragSpec::get_frag_spec_from_str`, which normalizes `pat_param` into `PAT` and returns `INVALID` for unknown names.
- Macro definitions are created through factories: `MacroRulesDefinition::mbe(...)` for legacy rules and `decl_macro(...)` for macro 2.0.
- Macro invocations are intentionally created as `Regular(...)` first because builtin-vs-regular status cannot be known during parsing; later expansion can call `map_to_builtin(...)` or construct a builtin invocation directly.
- Builtin macro invocations can carry `pending_eager_invocs`, which the expander must resolve before retrying builtin transcription. That is the main nontrivial control loop encoded in this header.
- Attribute parsing proceeds from token stream to `parse_meta_item_seq()`, then into private routines that branch among path/meta-list/literal forms.

## Dependencies
- The header depends on the core AST layer, AST fragments, item declarations, location support, builtin macro definitions, and parser/lexer forward declarations.
- Builtin macro integration uses `MacroTranscriberFunc`, `BuiltinMacro`, `Fragment`, and `MacroInvocData`, all defined elsewhere in the Rust frontend.
- Attribute evaluation paths depend on `Session` for cfg predicate checks and on token infrastructure for `DelimTokenTree`, `Token`, and `const_TokenPtr`.

## Integration points
- Parser code creates matcher trees, macro rules, invocations, and raw attribute token trees against these declarations.
- Macro expansion uses `MacroRulesDefinition`, `MacroInvocation`, builtin transcriber callbacks, and eager-invocation queues.
- Because `MacroInvocation` implements item/pattern/type/expression interfaces simultaneously, downstream passes can postpone disambiguation until after macro expansion.
- Attribute handling and cfg stripping consume `MetaItem*::check_cfg_predicate()` and `to_attribute()` conversions.
- Visitor-based passes integrate through `accept_vis()` on matchers, invocations, and meta items.

## Risks
- `MacroInvocation`’s multiple inheritance is powerful but brittle; changes to shared interfaces or node-id ownership can break several grammar categories at once.
- Copy/assignment on repetition, matcher, and meta-sequence types reserve and append clones without first clearing vectors, so reassignment can duplicate children.
- Builtin macro state is partially tracked by both `kind` and `builtin_kind`; incorrect transitions could leave a logically builtin invocation missing required eager-invocation semantics.
- `dummy_builtin()` intentionally `rust_unreachable()`s, so any path that treats a non-builtin definition as builtin will fail hard.
- Attribute parsing lives in a special-purpose parser wrapper, which can drift from the main parser’s token semantics if grammar changes are not mirrored here.

## Test/build signals
- The file is declaration-heavy, but it points to clear regression areas: fragment-spec parsing, builtin macro remapping, eager builtin expansion, and attribute/meta parsing.
- Debug assertions on builtin access and invariant-preserving constructors provide failure points in checked builds.
- Build success alone is weak coverage here; meaningful tests need macro expansion cases across expression, item, type, and attribute positions.
