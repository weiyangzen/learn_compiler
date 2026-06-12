# Chunk Research: chunk_0735a86f2db7_0003

Source: `sources/llvm-project/clang-tools-extra/clangd/quality/model/forest.json`
Line range: 9515-14166

## Scope

This chunk is a JSON data slice from clangd's generated decision-forest code-completion model. It is not executable C++ source by itself, but it is an input artifact consumed by the decision forest code generator and compiled into the clangd completion-ranking runtime.

The requested line range overlaps four top-level decision trees in the JSON array:

- Tree 7: full tree spans lines 9318-10681; this chunk covers only lines 9515-10681.
- Tree 8: full tree spans lines 10682-12060; this chunk covers the whole tree.
- Tree 9: full tree spans lines 12061-13417; this chunk covers the whole tree.
- Tree 10: full tree spans lines 13418-14780; this chunk covers only lines 13418-14166.

Because the chunk begins and ends inside tree/node structure, the first visible line is the `feature` field of an `if_greater` node whose `"operation"` key is just before the chunk, and the last visible line is the `"operation"` key of another `if_greater` node whose feature, threshold, and children continue after the chunk.

## APIs And Data Model

The public contract visible here is the model JSON schema described by clangd's decision-forest tooling:

- `if_greater`: numeric decision node with `feature`, `threshold`, `then`, and `else`.
- `if_member`: enum/set decision node with `feature`, `set`, `then`, and `else`.
- `boost`: leaf node with a numeric `score`.

Within this chunk there are 862 visible `operation` fields:

- 279 `if_greater` numeric comparisons.
- 149 `if_member` enum-membership checks.
- 434 terminal `boost` leaves.

The model uses feature names declared in `quality/model/features.json`. Numeric features visible in this chunk include:

- `NumReferences`
- `NumNameInContext`
- `FractionNameInContext`
- `IsNameInContext`
- `IsInBaseClass`
- `FileProximityDistanceCost`
- `SemaFileProximityScore`
- `SymbolScopeDistanceCost`
- `SemaSaysInScope`
- `IsInstanceMember`
- `HadContextType`
- `HadSymbolType`
- `TypeMatchesPreferred`
- `IsImplementationDetail`
- `IsReservedName`

Enum features visible in this chunk are:

- `ContextKind`, using `clang::CodeCompletionContext::Kind` values such as `CCC_Expression`, `CCC_TopLevel`, `CCC_Type`, `CCC_Symbol`, member-access contexts, declaration/tag contexts, and preprocessor contexts.
- `SymbolCategory`, using `clang::clangd::SymbolQualitySignals::SymbolCategory` values such as `Namespace`, `Macro`, `Type`, `Function`, `Variable`, `Constructor`, `Destructor`, `Operator`, `Keyword`, and `Unknown`.
- `Scope`, using `clang::clangd::SymbolRelevanceSignals::AccessibleScope` values such as `FileScope`, `GlobalScope`, `FunctionScope`, and `ClassScope`.

Common thresholds are boolean-style `0.5`, proximity thresholds such as `SemaFileProximityScore >= 0.3` or `>= 0.8`, small scope/proximity costs such as `5.0`, `7.0`, `13.5`, and high reference-count cutoffs such as `51828.5`, `62580.5`, `176731.0`, `191566.0`, `281926.5`, `298482.5`, and `424244.0`. The chunk also contains sentinel-like `SymbolScopeDistanceCost` thresholds of `2147483648.0`.

Leaf scores in this chunk range from approximately `-0.135775` to `0.142472`; 87 visible leaves are negative and 347 are positive. These leaf scores are additive raw model outputs, later exponentiated by clangd's `evaluateDecisionForest()` path.

## Control Flow

Runtime control flow is generated from this JSON rather than handwritten here. `CompletionModelCodegen.py` lowers each tree into labels and gotos:

- An `if_greater` node jumps to its true child when `E.get<Feature>() >= threshold`; otherwise control falls through to the false child.
- An `if_member` node tests a bitmask representation of enum values and jumps to the true child when the current enum is in the node's set.
- A `boost` node returns the tree's score contribution and transfers evaluation to the next tree.

The forest-level control flow evaluates every top-level tree and sums one leaf score from each tree. For this chunk, tree 8 and tree 9 are fully visible and can be independently followed from root to leaf. Tree 7 and tree 10 cannot be fully reconstructed from this chunk alone because their roots or tails cross chunk boundaries.

The dominant branch structure in the visible range repeatedly splits on:

- Whether the completion is in `FunctionScope` and in expression/type/statement-like contexts.
- Whether the symbol type matches the preferred type.
- Whether the symbol is an implementation detail.
- Whether the name appears in surrounding context words.
- Whether the symbol has high or low reference counts.
- Whether the symbol is file-proximate or scope-proximate.
- Whether the context/category combination is top-level, namespace/type-oriented, symbol-oriented, expression-oriented, or member-access-oriented.

## State

This file declares no mutable storage and has no side effects. It encodes model state as nested JSON objects.

At runtime, state enters through the generated `Example` object populated in `DecisionForest.cpp` from:

- `SymbolQualitySignals`, including deprecation/reserved/implementation-detail flags, reference counts, and symbol category.
- `SymbolRelevanceSignals`, including context words, name matching in context, base-class/member status, file and scope proximity, accessible scope, completion context kind, type-match information, and whether context/symbol type information was available.

The visible decisions imply these state relationships:

- `TypeMatchesPreferred`, `HadContextType`, and `HadSymbolType` gate several positive boosts for type-compatible candidates, but also create separate behavior when type information is missing.
- `IsImplementationDetail` often leads to negative leaves when other relevance signals are weak.
- `NumReferences` is used both as a popularity signal and as a special-case discriminator for very high-reference symbols.
- `SemaFileProximityScore`, `FileProximityDistanceCost`, and `SymbolScopeDistanceCost` jointly model locality, with lower distance costs and high Sema proximity generally steering toward positive boosts.
- `ContextKind`, `Scope`, and `SymbolCategory` supply most of the categorical structure, especially around namespace/type/top-level completions versus expression/member-access completions.

## Dependencies

The chunk depends on the surrounding clangd completion model infrastructure:

- `quality/model/features.json` defines the legal feature names, feature kinds, enum types, and required headers for the generated runtime.
- `quality/CompletionModelCodegen.py` defines the exact semantics of `if_greater`, `if_member`, and `boost`, including `>=` comparison for `if_greater`.
- `DecisionForest.cpp` maps clangd quality/relevance signals into the generated `Example` setters and then computes `pow(Base, Evaluate(E))`.
- `Quality.h`, `CodeComplete.cpp`, and related clangd completion code define and populate the quality/relevance signals whose values this model tests.
- `quality/README.md` documents the JSON schema and forest evaluation model.

The JSON file itself is also structurally dependent on array ordering: the top-level list is the forest, and each top-level object is one tree. A consumer must preserve ordering because every tree contributes to the final summed prediction.

## Risks

- The chunk boundaries are not semantic boundaries. Line 9515 starts inside an `if_greater` node, and line 14166 ends just before the remaining contents of another `if_greater` node. Partial parsing of this chunk alone will not produce valid JSON.
- Generated code relies on exact feature spelling. A typo in `feature` names or enum values would break code generation or produce invalid generated C++.
- `if_greater` is implemented as `>=`, not strictly greater. Manual readers may misread the operation name and misunderstand boundary behavior at thresholds such as `0.5`, `1.5`, or `0.800000011920929`.
- Floating-point thresholds are order-encoded by the generator for fast comparisons. Any change in numeric representation, especially for values near binary-feature thresholds or precise float constants, can alter generated branch behavior.
- Large thresholds such as `2147483648.0` for `SymbolScopeDistanceCost` and high `NumReferences` cutoffs look sentinel-like or distribution-specific. Changing their type, precision, or source feature range could make branches unreachable or unexpectedly hot.
- Most visible leaves are positive but some negative leaves are sizable. Small JSON edits can shift ranking multiplicatively after `pow(Base, Evaluate(E))`, so local score changes may have nonlocal completion-ranking effects.
- The model comments and training provenance are not present in this chunk. It is not possible to infer whether any individual branch is intentional, overfit, obsolete, or protected by tests from this JSON slice alone.

## Unresolved Cross-Chunk References

- Previous chunk: required for the root and earlier branches of tree 7, including the node whose `"feature": "SemaFileProximityScore"` appears at line 9515.
- Following chunk: required for the remainder of tree 10, starting with the `if_greater` node opened at line 14166 and ending at line 14780.
- Full `forest.json`: required to know the total prediction contribution from all 300 trees. This chunk covers only parts of trees 7 and 10 plus complete trees 8 and 9.
- Generated `CompletionModel.h/.cpp`: not present in the source model directory; produced by CMake/codegen and needed to inspect the exact emitted C++ labels and helper accessors.
- Training data and model generation pipeline: not visible here, so feature importance, intended distribution, and validation metrics for these trees remain outside this chunk.
