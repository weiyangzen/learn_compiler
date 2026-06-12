# Chunk Research: chunk_13aa31194ac4_0096

Source path: `sources/llvm-project/clang-tools-extra/clangd/quality/model/forest.json`
Line range: 397797-402078

## Scope

This chunk is a middle slice of clangd's generated completion-ranking decision forest. It contains the tail of one tree, three complete tree objects, and the beginning of another tree:

- Lines 397797-397997 finish a tree whose root and upper predicates are in the previous chunk.
- Lines 397998-399364 define a complete tree rooted at `NumReferences >= 281926.5`.
- Lines 399365-400560 define a complete tree rooted at `NumReferences >= 33.5`.
- Lines 400561-401932 define a complete tree rooted at `NumReferences >= 1555.5`.
- Lines 401933-402078 start a tree rooted at `NumReferences >= 241.5`; its lower branches continue in the next chunk.

The visible JSON is model data, not handwritten runtime code. It uses the three decision-forest operations described by clangd's quality model: `if_greater`, `if_member`, and leaf `boost` scores.

## APIs And Data Defined

The chunk contributes decision-tree nodes consumed by `CompletionModelCodegen.py` to generate the compiled `CompletionModel` inference runtime. There are no C++ functions, classes, or public symbols declared directly in this JSON, but the data is part of the model API expected by the generator:

- `if_greater` numerical predicates compare generated example getters against a threshold. The generator emits checks shaped like `E.get<Feature>() >= <threshold>`.
- `if_member` enum predicates test membership in a bitset for enum-valued features such as `ContextKind`, `SymbolCategory`, and `Scope`.
- `boost` leaves provide additive prediction values; `DecisionForest.cpp` later exponentiates the summed forest prediction as part of code-completion scoring.

Visible operation counts in this line range are 343 `if_greater` nodes, 74 `if_member` nodes, and 421 `boost` leaves. Feature use is heavily weighted toward reference/popularity and locality signals:

- `NumReferences`: 140 predicates.
- `FileProximityDistanceCost`: 96 predicates.
- `ContextKind`: 55 predicates.
- `FractionNameInContext`: 31 predicates.
- `SymbolScopeDistanceCost`: 21 predicates.
- `SymbolCategory` and `HadContextType`: 16 predicates each.
- Smaller roles: `SemaSaysInScope`, `SemaFileProximityScore`, `NumNameInContext`, `HadSymbolType`, `Scope`, `IsNameInContext`, `IsImplementationDetail`, `TypeMatchesPreferred`, and `IsDeprecated`.

Leaf scores in this chunk range from approximately `-2.90571` at line 400751 to `1.12202` at line 397953. The largest positive leaf belongs to the tail of the previous tree and rewards a path involving high `FileProximityDistanceCost`, selected symbol categories, and the prior chunk's upper predicates. The strongest negative leaf appears in the `NumReferences >= 33.5` tree when `NumNameInContext >= 1.5`, `FractionNameInContext >= 0.11437908560037613`, and `FileProximityDistanceCost >= 22.5`.

## Control Flow

At runtime, each tree is traversed from its root to one leaf. For this JSON format, `if_greater` follows the `then` branch when the feature is greater than or equal to the threshold, and `if_member` follows the `then` branch when the feature value is in the listed set. The selected leaf score is added to the forest total.

The first visible partial tree continues a branch over comparatively low `NumReferences` values around `350.5-394.5`. Its visible logic combines `TypeMatchesPreferred` from the previous chunk with local `NumReferences`, `FileProximityDistanceCost`, `FractionNameInContext`, `ContextKind`, `SymbolScopeDistanceCost`, and `SymbolCategory`. Notable paths include:

- `ContextKind == CCC_Type` branches that inspect scope distance, context-name fraction, and references.
- A `NumReferences >= 349.5` branch where large file-distance cost can penalize, while selected categories in class/statement/top-level contexts can strongly reward.
- A low-reference fallback leaf near zero (`-0.00010970543371513486`).

The complete tree at lines 397998-399364 is organized primarily by very high reference counts:

- `NumReferences >= 296854.0` is shallow and mostly splits on whether the context is class/symbol/new-name/type.
- The `281926.5 <= NumReferences < 296854.0` branch differentiates expression, parenthesized expression, and top-level contexts from other contexts, then mixes name-in-context fraction, file proximity, and context-type availability.
- The `241916.0 <= NumReferences < 281926.5` branch first checks broad symbol categories, then uses semantic file proximity, scope distance, function category, context type, and context kind.
- Lower branches cover `188273.5`, `176731.0`, `167779.0`, `154962.0`, `96602.0`, and `104028.0` reference thresholds, with additional gating on `Scope`, `SemaSaysInScope`, file proximity, and context-kind groups.

The complete tree at lines 399365-400560 starts with `NumReferences >= 33.5` and is more sensitive to local relevance and scope-distance signals than raw popularity alone:

- High scope-distance branches (`SymbolScopeDistanceCost >= 1.0`, `>= 7.0`, and `>= 23.0`) split on context kind, context type, symbol category, file proximity, and reference micro-ranges.
- Midrange reference paths contain many tight `NumReferences` thresholds and name-context checks, including `NumNameInContext`, `FractionNameInContext`, `IsNameInContext`, and `TypeMatchesPreferred`.
- A low-scope or low-reference path falls back through file-distance and context-kind groupings, then into a category branch that includes `IsImplementationDetail` and `SemaFileProximityScore`.

The complete tree at lines 400561-401932 starts at `NumReferences >= 1555.5`:

- The high-reference side uses `SymbolScopeDistanceCost`, broad `SymbolCategory` groups, and context groups, then narrows through `FileProximityDistanceCost`, local reference thresholds, `FractionNameInContext`, semantic scope/proximity, and type-context flags.
- One branch contains a sentinel-like `SymbolScopeDistanceCost >= 2147483648.0` threshold, suggesting the model can distinguish an extreme or encoded "unbounded" scope-distance value.
- The low-reference side around `1512.5-1523.5` uses context membership, semantic scope, file proximity, and category membership to select modest positive or negative boosts.

The final visible partial tree at lines 401933-402078 begins with `NumReferences >= 241.5`, then checks `SymbolScopeDistanceCost >= 1.0` and `IsDeprecated >= 0.5`. Its visible deprecated-symbol path can either boost when file distance is high or heavily penalize when nearby (`-1.0331112146377563`). The non-deprecated visible path checks symbol category, scope, context type, context kind, and multiple `NumReferences` and file-proximity thresholds before the chunk ends mid-branch.

## State And Data Effects

The chunk has no mutable state and performs no direct I/O. Its effect is through generated inference code:

- It changes the additive prediction returned by `Evaluate(E)` for code-completion candidates whose feature vector reaches one of these leaves.
- The prediction contributes to `DecisionForestScores::ExcludingName` after exponentiation in `DecisionForest.cpp`.
- The features used here are populated from `SymbolQualitySignals`, `SymbolRelevanceSignals`, and derived proximity data, including reference counts, context kind, semantic in-scope state, name-context overlap, symbol category, type-context availability, and file/scope proximity distances.
- Because the model is additive across all trees, even small leaves in this chunk combine with hundreds of other tree outputs. Large leaves such as `-2.90571`, `-1.51956`, `-1.03311`, and `1.12202` are locally high-impact paths.

## Dependencies

- `sources/llvm-project/clang-tools-extra/clangd/quality/model/features.json` defines the feature names and their number/enum kinds.
- `sources/llvm-project/clang-tools-extra/clangd/quality/CompletionModelCodegen.py` parses this JSON and emits the runtime decision forest implementation.
- `sources/llvm-project/clang-tools-extra/clangd/quality/CompletionModel.cmake` wires `forest.json` and `features.json` into the generated `CompletionModel` build.
- `sources/llvm-project/clang-tools-extra/clangd/DecisionForest.cpp` constructs the model input example from quality/relevance signals and applies the generated evaluator.
- `sources/llvm-project/clang-tools-extra/clangd/CodeComplete.cpp` uses the resulting `DecisionForestScores` when the decision-forest ranking model is enabled.
- Enum-valued predicates depend on `clang::CodeCompletionContext::Kind`, `clang::clangd::SymbolQualitySignals::SymbolCategory`, and the scope enum referenced by `features.json`.

## Risks And Invariants

- The chunk is not standalone JSON: the first visible object begins inside an existing tree and the last visible object ends inside another tree. Parsing or validating only this range will fail structurally.
- The model schema is rigid. Every internal node must have `operation`, `feature`, and exactly the expected branch fields; `if_greater` nodes need numeric `threshold`, `if_member` nodes need a valid enum `set`, and `boost` leaves need `score`.
- Feature names must exactly match `features.json`; a typo would break generation or generate invalid accessor calls.
- Enum strings must match the generated enum encodings. Invalid `ContextKind`, `SymbolCategory`, or `Scope` members would break generated bitset expressions.
- The generator treats `if_greater` as greater-than-or-equal despite the operation name. Any research, tests, or manual rewrites must preserve that boundary behavior for thresholds such as `0.5`, tight reference cutoffs, and proximity-distance cutoffs.
- Very large and tightly clustered thresholds are meaningful model artifacts. Values such as `2147483648.0`, `281926.5`, `296854.0`, and many half-step reference thresholds should not be normalized or rounded.
- Large negative and positive leaves can dominate local score contributions. Manual edits to scores, branch polarity, or enum sets would silently change completion ordering rather than causing obvious compile errors.
- Some branches intentionally repeat broad enum sets and near-identical proximity thresholds. Deduplication would be risky because branch position in the tree determines which conditions have already been satisfied.

## Unresolved Cross-Chunk References

- The root and upper predicates for the partial tree ending at line 397997 are in the previous chunk, including the context needed to interpret the visible high positive leaf at line 397953.
- The tree starting at line 401933 continues after line 402078; its remaining `else` branches and final leaves are outside this chunk.
- The total forest prediction cannot be determined from this chunk alone because all other trees in `forest.json` also add scores.
- The exact generated C++ labels and ordering are determined by `CompletionModelCodegen.py` over the full forest, not by this slice alone.
- Feature value derivation details for `FileProximityDistanceCost`, `SymbolScopeDistanceCost`, `Scope`, `ContextKind`, and semantic proximity signals are in clangd completion and quality code outside this JSON chunk.
