# Chunk Research: chunk_0991fb6fd049_0058

Source path: `sources/llvm-project/clang-tools-extra/clangd/quality/model/forest.json`
Line range: 247757-251812

## Scope

This chunk is a mid-file slice of clangd's generated completion-ranking forest. The file is a JSON array of decision trees; each tree is composed from `if_greater`, `if_member`, and `boost` nodes. This requested range is not aligned to whole JSON objects: it starts inside a tree that began in the previous chunk, contains two complete top-level trees, starts a third complete tree, and ends inside that third tree.

Visible top-level object boundaries in this range:

- Lines 247757-248227: tail of a tree whose root and earlier branch predicates are outside this chunk.
- Lines 248228-249535: complete top-level tree rooted at `IsReservedName > 0.5`.
- Lines 249536-250864: complete top-level tree rooted at `FractionNameInContext > 0.07417582720518112`.
- Lines 250865-251812: beginning of a top-level tree rooted at `SemaFileProximityScore > 0.800000011920929`; its lower branches continue into the next chunk.

The chunk has no executable C++ and declares no clangd APIs. Its operational API is the model schema consumed by clangd ranking code: tree nodes inspect named completion features and return additive score boosts.

## APIs And Data Model

- `operation: "if_greater"` compares a numeric feature against a floating-point threshold and selects `then` or `else`.
- `operation: "if_member"` tests whether a categorical feature value is in a literal `set`.
- `operation: "boost"` is a leaf node that contributes a floating-point score to the final model total.
- The visible range contains 292 `if_greater` nodes, 85 `if_member` nodes, and 386 `boost` leaves.
- Numeric features visible here include `FileProximityDistanceCost`, `SemaFileProximityScore`, `SymbolScopeDistanceCost`, `NumReferences`, `NumNameInContext`, `FractionNameInContext`, `HadContextType`, `HadSymbolType`, `TypeMatchesPreferred`, `IsImplementationDetail`, `IsInBaseClass`, `IsInstanceMember`, `IsReservedName`, `IsDeprecated`, `IsNameInContext`, and `SemaSaysInScope`.
- Categorical features visible here include `ContextKind`, `Scope`, and `SymbolCategory`.
- `ContextKind` sets cover completion contexts such as `CCC_ArrowMemberAccess`, `CCC_DotMemberAccess`, `CCC_Expression`, `CCC_Symbol`, `CCC_SymbolOrNewName`, `CCC_TopLevel`, `CCC_Type`, `CCC_TypeQualifiers`, tag contexts, namespace contexts, preprocessor contexts, statement contexts, and parenthesized expressions.
- `Scope` sets reference `ClassScope`, `FunctionScope`, `GlobalScope`, `FileScope`, and `NamespaceScope`.
- `SymbolCategory` sets include `Constructor`, `Destructor`, `Function`, `Keyword`, `Macro`, `Namespace`, `Operator`, `Type`, `Unknown`, and `Variable`.

Score leaves in this chunk are mostly small additive corrections around zero, with several large penalties. Visible notable leaves include negative boosts such as `-2.5841033458709717`, `-1.0155678987503052`, `-0.9717908501625061`, `-0.9589225053787231`, `-0.9552164077758789`, and positive boosts such as `0.2992783188819885`, `0.28423357009887695`, `0.21472430229187012`, `0.15809345245361328`, and `0.14400792121887207`.

## Control Flow

Control flow is pure decision-tree evaluation. A consumer starts at a tree root, evaluates one predicate at a time, descends through `then` or `else`, and stops at a `boost` leaf. The forest-level result is the sum of all tree leaves selected for the current completion candidate.

The partial tree at the start continues a branch that was already filtered by predicates outside this chunk. Within the visible tail, it further branches on file proximity, scope, context kind, semantic file-proximity score, symbol category, reference count, and name/context matching. It contains a path where distant file proximity with certain context categories uses nested `NumReferences` checks and another path where low name-in-context fractions combine with file-proximity thresholds to decide between small penalties and a large positive boost.

The complete tree at lines 248228-249535 first penalizes reserved names. Non-reserved candidates split on whether their type matches the preferred type. The preferred-type branch checks completion context, name frequency in context, fraction of name in context, symbol-scope distance, and base-class membership. The non-preferred branch differentiates symbol categories, instance members, base-class candidates, scope categories, deprecation, file proximity, semantic proximity, and reference counts.

The complete tree at lines 249536-250864 starts with `FractionNameInContext > 0.07417582720518112`. The true branch emphasizes context kind and constructor/type categories, then uses implementation-detail status, file proximity, symbol-scope distance, reference count, name count, semantic file proximity, scope, and context-type availability. The false branch is much smaller: it mostly boosts or mildly penalizes namespace/variable categories, high-reference namespace/symbol candidates, and implementation-detail symbols.

The partial tree starting at line 250865 first splits on high semantic file proximity. Its visible `then` side handles function/global scope with context and symbol category gates, then combines context-type availability, implementation-detail status, type matching, symbol-scope distance, file proximity, name-in-context fraction, and reference counts. Its visible `else` side starts with scope, context kind, file proximity, reference count, symbol category, name-frequency, base-class membership, and semantic proximity branches, but the final nested `else` continues beyond line 251812.

## State And Data Effects

- The chunk is static model data. It performs no mutation and has no local runtime state.
- Evaluation state is external: the clangd completion scorer supplies a feature vector for each completion candidate.
- Each tree contributes exactly one visible or non-visible leaf score to the forest total, depending on the candidate's features.
- The same features are tested repeatedly at different thresholds, so feature extraction consistency is critical. For example, `FileProximityDistanceCost`, `FractionNameInContext`, and `NumReferences` appear in many nested branches and strongly affect the selected leaf.
- Because line boundaries cut through tree objects, the score contribution for candidates entering the first and last visible subtrees cannot be fully understood from this chunk alone.

## Dependencies

- The data depends on clangd's model loader/evaluator understanding the exact JSON node schema: `operation`, `feature`, `threshold`, `set`, `then`, `else`, and `score`.
- Feature names must match the feature extraction code used by clangd completion quality scoring. Missing or renamed features would break evaluation or force default handling, depending on the loader implementation.
- Categorical strings must match clangd's encoded enum/string values for completion context, scope, and symbol category.
- The forest depends on surrounding array structure outside this chunk. The first visible node is not a valid standalone JSON value, and the last visible node is incomplete.
- The reportable behavior also depends on all other trees in `forest.json`, because this model is additive across the full forest rather than a single local tree.

## Risks

- Manual edits are high risk: changing a threshold, feature name, category string, or score silently changes completion ranking.
- Structural edits are especially risky because the first and last visible regions are partial JSON objects; validating only this line range as JSON would fail even if the whole file is valid.
- Large negative leaves in this chunk can dominate nearby small boosts, so accidental branch inversion or threshold rounding could cause visible completion-order regressions.
- Several predicates use precise floating-point thresholds such as `0.07417582720518112`, `0.800000011920929`, and `0.9285714626312256`; reducing precision would not be semantics-preserving.
- Repeated `ContextKind` and `SymbolCategory` membership sets are easy to misread because they differ by only one or two enum values across adjacent branches.

## Unresolved Cross-Chunk References

- The root and parent predicates for the branch visible at line 247757 are in the previous chunk. This chunk only shows the downstream leaves and nested branch refinements.
- The tree rooted at line 250865 continues after line 251812. The visible final branch is inside an `else` path under `SymbolScopeDistanceCost`, `FractionNameInContext`, and `FileProximityDistanceCost`; its remaining leaves and closing braces are in the next chunk.
- The full forest array brackets, neighboring tree separators, and model-level metadata, if any, are outside this range.
- Consumers of the feature names and categorical values are outside `forest.json`; this chunk cannot by itself identify whether the active evaluator treats unknown features as errors or defaults.
