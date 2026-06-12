# Chunk Research: chunk_c9450ccc8b36_0078

Source path: `sources/llvm-project/clang-tools-extra/clangd/quality/model/forest.json`
Line range: 327299-331523

## Scope

This chunk is a partial slice of clangd's generated code-completion decision forest model. The file is a JSON array of decision-tree objects consumed by `clang-tools-extra/clangd/quality/CompletionModelCodegen.py` to produce the compiled `CompletionModel` used by `DecisionForest.cpp`.

The line range is not aligned to full JSON-object boundaries. It begins inside an `else` branch of a prior tree, includes top-level tree boundaries at lines 327884, 329351, and 330643, and ends inside the tree that begins at line 330643. Therefore this chunk covers:

- tail of a preceding tree: lines 327299-327883.
- one complete tree rooted at `NumReferences >= 96602.0`: lines 327884-329350.
- one complete tree rooted at `TypeMatchesPreferred >= 0.5`: lines 329351-330642.
- head and middle of one tree rooted at `NumNameInContext >= 0.5`: lines 330643-331523, continuing in a later chunk.

## APIs And Data Shape

Visible model nodes use the documented `forest.json` schema:

- `operation: "if_greater"` nodes test numeric features against `threshold` and branch to `then` or `else`.
- `operation: "if_member"` nodes test enum-valued features against a string `set`.
- `operation: "boost"` nodes are leaves with a numeric `score`.

Within this chunk there are 794 visible operation entries:

- 399 `boost` leaves.
- 310 `if_greater` numeric splits.
- 85 `if_member` enum-membership splits.

The chunk references these numeric features from `quality/model/features.json`: `NumReferences`, `FileProximityDistanceCost`, `FractionNameInContext`, `SymbolScopeDistanceCost`, `NumNameInContext`, `HadContextType`, `HadSymbolType`, `SemaFileProximityScore`, `SemaSaysInScope`, `IsImplementationDetail`, `IsNameInContext`, `TypeMatchesPreferred`, `IsDeprecated`, and `IsInstanceMember`.

The chunk references these enum features:

- `ContextKind`, with frequent sets containing completion contexts such as `CCC_ArrowMemberAccess`, `CCC_DotMemberAccess`, `CCC_Expression`, `CCC_Symbol`, `CCC_SymbolOrNewName`, `CCC_Type`, `CCC_TopLevel`, `CCC_Statement`, `CCC_PreprocessorExpression`, and tag/member contexts.
- `SymbolCategory`, with sets over `Constructor`, `Destructor`, `Function`, `Keyword`, `Macro`, `Namespace`, `Operator`, `Type`, `Unknown`, and `Variable`.
- `Scope`, with visible values `FunctionScope`, `GlobalScope`, and `FileScope`.

Leaf boost scores in the visible range span approximately `-1.7015914916992188` to `0.8300885558128357`. Numeric thresholds span approximately `0.029411764815449715` to `2147483648.0`; the very large threshold appears in a `SymbolScopeDistanceCost` guard near the end of the partial preceding tree.

## Control Flow

Control flow is purely declarative tree evaluation. Runtime code generated from this JSON evaluates one root per tree, follows binary branches, returns one leaf score for that tree, and sums forest scores before `DecisionForest.cpp` exponentiates the total prediction with the configured base.

Important visible branch patterns:

- Lines 327299-327883 finish a nested `ContextKind`/`SymbolScopeDistanceCost`/`FractionNameInContext` region. The branch first separates common completion contexts from the remaining contexts, then special-cases `CCC_ClassStructUnion`, symbol categories, reference counts, and context-name overlap. Its visible leaves include moderate positive boosts around `0.15`, small near-zero boosts, and severe penalties such as `-1.7015914916992188`.
- The complete tree at lines 327884-329350 is dominated by very high `NumReferences` thresholds. It starts at `NumReferences >= 96602.0`, then refines with thresholds such as `101593.5`, `145961.5`, `94712.0`, `93746.0`, and `92754.0`. It combines these popularity-like splits with file proximity, context kind, sema scope, and context-word overlap.
- The complete tree at lines 329351-330642 starts with `TypeMatchesPreferred >= 0.5`. The true side first handles `CCC_Symbol` and `IsDeprecated`, with strong negative leaves for deprecated preferred-type symbol paths. Other paths combine `SymbolCategory`, `ContextKind`, `FileProximityDistanceCost`, name-in-context signals, implementation-detail status, and reference counts.
- The partial tree at lines 330643-331523 starts with `NumNameInContext >= 0.5`, returning a tiny positive boost immediately for the true branch. Its visible false branch falls into `SymbolScopeDistanceCost`, `FileProximityDistanceCost`, `ContextKind`, `SymbolCategory`, and `NumReferences` tests. This visible region includes a notable positive leaf `0.8300885558128357` when high-reference candidates in certain categories are not sema-in-scope after passing low scope-distance tests.

## State

This file stores no mutable runtime state. It is model state: a serialized set of learned tree parameters. The effective runtime state comes from the `Example` object populated in `DecisionForest.cpp` from `SymbolQualitySignals` and `SymbolRelevanceSignals`.

Visible state dependencies include:

- Symbol quality: deprecation, implementation detail, reference count, and symbol category.
- Symbol relevance: context kind, semantic in-scope signal, file proximity score/cost, scope proximity cost, type compatibility, context-word matches, had-context-type, had-symbol-type, and instance-member status.
- Derived values: `NumNameInContext` and `FractionNameInContext` depend on context words matching the candidate name before model evaluation.

Because each `boost` leaf contributes to a generated forest score, local changes to any threshold, enum set, or score alter ranking behavior for code-completion candidates.

## Dependencies

Primary dependencies visible from this chunk:

- `quality/model/features.json` defines the allowed feature names, kinds, enum types, and headers. Every feature string in this chunk must remain consistent with that file.
- `quality/CompletionModelCodegen.py` loads `forest.json`, compiles `if_greater`, `if_member`, and `boost` nodes, and emits generated C++.
- `DecisionForest.cpp` fills the generated model's `Example` fields from clangd quality/relevance signals and calls `Evaluate(E)`.
- `Quality.h` and `Quality.cpp` define and compute many source signals used here, including reference count, category, proximity, semantic scope, and context/type flags.
- `CodeComplete.cpp` uses `evaluateDecisionForest` when the `DecisionForest` ranking model is selected.

The model also depends on enum spelling stability for `clang::CodeCompletionContext::Kind`, `SymbolQualitySignals::SymbolCategory`, and `SymbolRelevanceSignals::AccessibleScope`; `if_member` code generation turns string names into C++ enum bit masks.

## Risks

- Chunk-boundary risk: this report cannot validate the full JSON balance or full semantics of the partial trees because the range starts and ends inside nested objects.
- Schema fragility: typoing a feature name, enum value, operation name, `then`, `else`, `threshold`, `set`, or `score` field would break code generation or silently change generated inference logic.
- Ranking sensitivity: some leaves carry large negative or positive boosts, especially around deprecation, high reference counts, file proximity, and sema scope. Small threshold edits could noticeably reorder completion candidates.
- Floating-point/codegen sensitivity: `if_greater` thresholds are converted by codegen into order-encoded comparisons. Threshold values such as `2147483648.0`, tiny fractions, and exact half-step reference thresholds should be treated as generated model data rather than hand-authored constants.
- Enum cardinality and names matter: `if_member` nodes are emitted as bit masks, so enum expansion or renamed enum constants in clang APIs must be reflected in `features.json` and model data.
- Testing gap in this chunk alone: correctness is best validated by regenerating the model and running decision-forest and code-completion ranking tests, not by line-local inspection.

## Unresolved Cross-Chunk References

- The parent conditions leading into line 327299 are in the previous chunk. This report can describe visible nested branches but not the full path predicates for the first `else` branch.
- The tree starting at line 330643 continues after line 331523. Later chunks must cover the remaining `FileProximityDistanceCost >= 8.5` branch and all closing branches/leaves.
- Whole-file forest behavior requires summing all trees in `forest.json`; the local boost values here are only per-tree leaf contributions.
- The generated `CompletionModel.cpp` output is not present in this source chunk; cross-file research should connect this model slice to generated labels and `Evaluate(E)` control flow if needed.
