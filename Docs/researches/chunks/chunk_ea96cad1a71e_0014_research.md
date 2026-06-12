# Chunk Research: chunk_ea96cad1a71e_0014

Source path: `sources/llvm-project/clang-tools-extra/clangd/quality/model/forest.json`
Line range: 58911-63331

## Scope

This chunk is a fragment of clangd's code-completion ranking forest model. It contains the tail of one decision tree, three complete top-level tree objects, and the beginning of the next tree:

- Lines 58911-58962: closing portion of a tree that started before this chunk.
- Lines 58963-60365: complete tree rooted at `if_member` on `Scope in ["FunctionScope"]`.
- Lines 60366-61788: complete tree rooted at `if_member` on `Scope in ["FunctionScope"]`.
- Lines 61789-63230: complete tree rooted at `if_member` on `Scope in ["FunctionScope"]`.
- Lines 63231-63331: opening portion of the next tree, also rooted at `if_member` on `Scope in ["FunctionScope"]`, truncated mid-branch.

The chunk is not standalone JSON because both boundaries cut through top-level tree objects. Within the visible range there are 396 `boost` leaves, 272 `if_greater` internal tests, and 125 `if_member` internal tests.

## APIs And Data Shape

The visible API is the serialized model schema consumed by clangd's decision-forest evaluator:

- `operation: "if_member"` branches by set membership for categorical features.
- `operation: "if_greater"` branches by numeric threshold comparison.
- `operation: "boost"` is a leaf that contributes a floating-point score to the final ranking.
- Internal nodes use `feature`, plus either `set` or `threshold`, and have `then` / `else` child nodes.

The chunk references only model features, not functions or classes directly. Feature names visible here are:

- Name/context features: `IsNameInContext`, `NumNameInContext`, `FractionNameInContext`.
- Type features: `HadContextType`, `HadSymbolType`, `TypeMatchesPreferred`.
- Symbol attributes: `SymbolCategory`, `Scope`, `IsInstanceMember`, `IsInBaseClass`, `IsImplementationDetail`, `IsReservedName`, `IsDeprecated`.
- Ranking-distance/proximity features: `FileProximityDistanceCost`, `SymbolScopeDistanceCost`, `SemaFileProximityScore`, `SemaSaysInScope`.
- Usage popularity: `NumReferences`.
- Completion context: `ContextKind`.

Categorical values include clangd completion contexts such as `CCC_ArrowMemberAccess`, `CCC_DotMemberAccess`, `CCC_Expression`, `CCC_Statement`, `CCC_Type`, `CCC_Symbol`, and tag/top-level/preprocessor contexts. Symbol categories include `Constructor`, `Destructor`, `Function`, `Keyword`, `Macro`, `Namespace`, `Operator`, `Type`, `Unknown`, and `Variable`. Scope values include `FunctionScope`, `ClassScope`, and `GlobalScope`.

## Control Flow

All complete trees in this chunk first separate `FunctionScope` candidates from all other scopes.

For `FunctionScope`, the trees are shallow and mostly positive:

- The tree beginning at line 58963 checks `TypeMatchesPreferred`; both branches boost positively, with a larger score when the preferred type matches.
- The tree beginning at line 60366 uses a similar `TypeMatchesPreferred` gate for `FunctionScope`.
- The tree beginning at line 61789 tests `FractionNameInContext > 0.0607316717505455`; both branches boost positively.
- The partial tree beginning at line 63231 repeats the same `FunctionScope` / `FractionNameInContext` opening pattern.

For non-function scopes, the trees are deeper and combine context, symbol category, proximity, popularity, and type-match signals:

- Name-in-context and repeated-name signals (`IsNameInContext`, `NumNameInContext`, `FractionNameInContext`) route candidates into specialized branches.
- `NumReferences` has many thresholds, from small gates like `0.5`, `1.5`, and `6.5` to very large popularity cutoffs such as `68401.0`, `104000.0`, and `281926.5`.
- Distance/proximity features repeatedly refine branches: `FileProximityDistanceCost` uses local thresholds such as `4.5`, `8.5`, `9.5`, `10.5`, `13.5`, `19.5`, and sentinel-like thresholds at `2147483648.0`; `SymbolScopeDistanceCost` uses thresholds such as `1.0`, `3.0`, `5.0`, `7.0`, and `11.0`.
- `ContextKind` membership sets are broad and often distinguish member access, expressions, statements, symbol contexts, type contexts, namespace contexts, and declaration/tag contexts.
- `SymbolCategory` membership frequently splits macros/namespaces/types/variables from callable or special categories, with separate handling for `Function`, `Variable`, `Type`, and implementation-detail/reserved/deprecated symbols.

Leaf scores in this chunk range from `-0.35184887051582336` to `0.20917820930480957`. Most leaves are small additive corrections, but several branches contain strong penalties for poor symbol/context matches, implementation details, reserved names, or mismatched preferred type, and strong boosts for high-reference or context-aligned candidates.

## State And Dependencies

This file is static model data. It does not mutate runtime state by itself. Runtime state is supplied by clangd's completion-ranking feature extraction pipeline, which must produce the feature values named above with matching categorical enums and numeric semantics.

Dependencies visible from the chunk:

- The evaluator must understand the three operation names: `if_member`, `if_greater`, and `boost`.
- The evaluator must treat `then` / `else` recursively and accumulate `boost` scores across top-level trees in the forest.
- The feature extractor must provide all referenced feature values. Missing or renamed features would make these trees invalid or change ranking behavior.
- Categorical values in `ContextKind`, `SymbolCategory`, and `Scope` must remain stable across model generation and consumption.

## Risks

- The chunk boundaries are unsafe for direct JSON parsing: line 58911 starts inside a `set` array from a previous tree, and line 63331 ends immediately after a `then` key in a nested branch of the next tree.
- Several branches rely on sentinel-like numeric values such as `FileProximityDistanceCost > 2147483648.0`; evaluator changes around infinity, missing distance, integer conversion, or float precision could alter these decisions.
- Very large `NumReferences` thresholds make the model sensitive to reference-count scaling and indexing semantics.
- The model contains many small positive and negative `boost` values, so hand edits or formatting mistakes can subtly affect ranking even when JSON remains syntactically valid.
- Broad `ContextKind` and `SymbolCategory` sets assume enum spelling stability. Adding or renaming categories without regenerating the model may route candidates through unintended `else` paths.

## Unresolved Cross-Chunk References

- The tree ending at line 58962 begins before this chunk. Its root feature and earlier control-flow path are not visible here, so the first visible leaves cannot be interpreted as a complete top-level tree.
- The tree beginning at line 63231 continues after this chunk. Only its `FunctionScope` branch and the early non-function branch through `IsNameInContext`, `NumNameInContext`, `NumReferences`, `TypeMatchesPreferred`, `ContextKind`, `FractionNameInContext`, `SymbolCategory`, `FileProximityDistanceCost`, and `NumNameInContext` are visible.
- The surrounding forest-level array, metadata, model versioning, and consumer code are outside this chunk. This report therefore covers local tree behavior only, not the complete forest score or file-level schema.
