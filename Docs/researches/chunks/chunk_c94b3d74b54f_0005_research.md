# Chunk Research: chunk_c94b3d74b54f_0005

Source: `sources/llvm-project/clang-tools-extra/clangd/quality/model/forest.json`  
Line range: 18794-23374

## Scope

This chunk is a slice of clangd's generated decision-forest model data for code-completion ranking. It is JSON, not hand-written executable code. The range starts inside one decision tree, contains three complete top-level tree objects, and ends inside the next tree:

- Lines 18794-18973 are the tail of the tree that began before this chunk.
- Lines 18974-20396, 20397-21830, and 21831-23310 are complete top-level decision trees.
- Lines 23311-23374 begin the following tree and stop while that tree's root branch is still open.

Within this slice, the model uses only the supported node operations: `if_member`, `if_greater`, and `boost`. The local operation count is 164 `if_member` nodes, 236 `if_greater` nodes, and 405 `boost` leaves. Leaf scores in this range run from about `-0.244559` to `0.135112`, with 303 positive leaves and 102 negative leaves.

## APIs And Data Contract

`forest.json` is consumed by `clang-tools-extra/clangd/quality/CompletionModelCodegen.py`, together with `quality/model/features.json`. The generated C++ runtime exposes an `Example` class and `float Evaluate(const Example&)`. In clangd, `DecisionForest.cpp` populates the generated `Example` from `SymbolQualitySignals` and `SymbolRelevanceSignals`, calls `Evaluate(E)`, then exponentiates the accumulated tree score into a multiplicative completion-ranking boost.

The JSON API shape visible in this chunk is:

- `if_greater`: numeric predicate with `feature`, floating-point `threshold`, `then`, and `else`. The code generator implements this as `E.getFeature() >= threshold` after order-encoding floating-point inputs.
- `if_member`: enum predicate with `feature`, `set`, `then`, and `else`. The generated code represents enum membership as a bitset test.
- `boost`: leaf node with one `score`; the generated tree function returns that score.

The features referenced in this range are all declared in `features.json`. Numeric features include `NumReferences`, `TypeMatchesPreferred`, `FileProximityDistanceCost`, `SymbolScopeDistanceCost`, `FractionNameInContext`, `SemaFileProximityScore`, `NumNameInContext`, `IsInstanceMember`, `IsInBaseClass`, `IsNameInContext`, `IsReservedName`, `IsImplementationDetail`, `HadSymbolType`, `HadContextType`, and `SemaSaysInScope`. Enum features are `ContextKind`, `SymbolCategory`, and `Scope`.

## Control Flow

Control flow is tree traversal encoded as nested JSON:

1. A top-level tree tests a feature at its root.
2. Each `if_greater` or `if_member` node selects its `then` child on a true predicate and its `else` child otherwise.
3. Traversal stops at a `boost` leaf and contributes that leaf's score to the decision forest's total.
4. The generated `Evaluate` function sums all tree scores across the full `forest.json`; this chunk contributes only the local tree fragments and complete trees.

The three complete trees in this range share a high-level pattern. They first separate candidates in `FunctionScope` from other scopes. The function-scope branch rewards expression, parenthesized-expression, statement, symbol, and type contexts when `TypeMatchesPreferred` is true, with fallback positive boosts based on name-in-context features. The non-function-scope branch usually checks very high `NumReferences` thresholds first, then descends into context/category/proximity tests for lower-reference symbols.

Several local paths emphasize completion context:

- Lines 18801-18823 prefer namespace or symbol-or-new-name contexts for common symbol categories, with a fallback split on `FileProximityDistanceCost`.
- Lines 18826-18861 penalize large `SymbolScopeDistanceCost` and reserved names for broad expression/type contexts.
- Lines 19758-19867 split by declaration-like contexts, file proximity, semantic file proximity, namespace category, and symbol scope distance.
- Lines 21066-21158 handle low-to-moderate reference counts using context membership, `NumReferences`, `FractionNameInContext`, `HadSymbolType`, preferred type matching, semantic proximity, and file distance.
- Lines 22252-22329 use context membership plus `IsInBaseClass`, `IsInstanceMember`, and `NumNameInContext` to adjust member/base-class candidates.
- Lines 22335-22420 continue base-class and type/scope-sensitive scoring, including a strong positive path for `SymbolCategory == Type` in `ClassScope` or `CCC_Symbol`.
- Lines 23311-23374 start another tree with the same broad root shape: `Scope == FunctionScope`, then expression/statement/symbol/type contexts and `TypeMatchesPreferred`, before the chunk ends in the non-function high-reference branch.

## State And Data Flow

This file does not mutate runtime state directly. Its state is declarative model data that becomes generated C++ code during the build.

The runtime input state comes from clangd ranking signals:

- Quality-derived fields: reserved-name status, implementation-detail status, reference count, and symbol category.
- Relevance-derived fields: name/context-word overlap, base-class status, file proximity distance, semantic file proximity score, scope proximity distance, Sema in-scope status, accessible scope, completion context kind, instance-member status, context/symbol type availability, and preferred type matching.

The local model heavily uses `ContextKind` and `SymbolCategory` membership tests to partition candidates, then uses numeric refinements. The most frequent numeric thresholds are boolean-style `0.5` checks for features represented as numbers, `0.800000011920929` checks for `SemaFileProximityScore`, small integral thresholds for proximity/name-count features, and very large `NumReferences` thresholds such as `281926.5` and `820317.5` for extremely common symbols.

The output state is the returned leaf score for each tree. In the full model these scores are accumulated by `Evaluate(E)`. `DecisionForest.cpp` then converts that additive prediction into `pow(Base, Evaluate(E))`, applies extra adjustments for fix-its, forbidden symbols, and keywords, and multiplies by name match for the final completion score.

## Dependencies

The chunk depends on the decision-forest schema described by `clangd/quality/README.md` and implemented by `CompletionModelCodegen.py`.

It also depends on `quality/model/features.json` for feature declarations and enum metadata:

- `SymbolCategory` maps to `clang::clangd::SymbolQualitySignals::SymbolCategory` from `Quality.h`.
- `ContextKind` maps to `clang::CodeCompletionContext::Kind` from `clang/Sema/CodeCompleteConsumer.h`.
- `Scope` maps to `clang::clangd::SymbolRelevanceSignals::AccessibleScope` from `Quality.h`.

Runtime values are supplied by `clangd/DecisionForest.cpp`, `Quality.h`, and completion-ranking code that constructs `SymbolQualitySignals` and `SymbolRelevanceSignals`. Build integration depends on `quality/CompletionModel.cmake`, which invokes the code generator over the model directory.

## Risks And Edge Cases

- The requested line range is not aligned to top-level JSON object boundaries. Reading this chunk alone cannot reconstruct the first partial tree or the final partial tree.
- `forest.json` is generated/trained model data. Manual edits are risky because they can silently change ranking behavior and may be overwritten by model regeneration.
- Threshold semantics are generated-code semantics, not plain JSON commentary: `if_greater` is implemented as greater-than-or-equal after float order encoding. Boundary values such as `0.5`, `0.800000011920929`, and large reference thresholds must be preserved exactly.
- Enum membership relies on enum names matching the C++ enums declared in `features.json`. Renaming or reordering C++ enum values without regenerating the model can break generated code or alter bitset interpretation.
- Many paths combine correlated relevance signals, such as semantic file proximity, file distance cost, scope distance cost, and Sema in-scope status. Changes to the upstream derivation of these values can alter the meaning of thresholds in this model.
- The chunk includes negative leaves for reserved names, nonmatching contexts, low references, high scope/file distance, and some base-class/member cases. These are ranking penalties rather than hard filters, so downstream scoring still combines them with all other trees and name match.
- Very large `NumReferences` thresholds distinguish highly popular symbols. If reference-count collection or normalization changes, these branches may become poorly calibrated.

## Unresolved Cross-Chunk References

- The tree containing lines 18794-18973 starts before this chunk. Its root predicates and earlier branches are unresolved here.
- The tree starting at line 23311 continues after line 23374. The rest of its non-function-scope high-reference branch and lower-reference branch are unresolved here.
- The full forest score requires all trees in `forest.json`; this chunk only documents a local slice and cannot describe total model behavior.
- Feature value derivation for `FileProximityDistanceCost`, `SymbolScopeDistanceCost`, context-word overlap, and semantic proximity is outside this file and must be read from clangd relevance/quality code.
- Model provenance, training data, and regeneration procedure are not present in this chunk. This report only describes the checked-in JSON behavior visible in the requested range.
