# Chunk Research: chunk_dd348964e8d0_0007

Source path: `sources/llvm-project/clang-tools-extra/clangd/quality/model/forest.json`
Line range: 27932-32442

## Scope

This chunk is a middle slice of clangd's generated code-completion decision forest model. The file is a JSON array of decision trees consumed by the completion-model code generator; this range contains trained model data rather than handwritten C++ APIs.

The range starts inside an existing tree, completes that tree at line 29036, contains three top-level tree roots beginning at lines 29037, 30476, and 31871, and ends in the middle of the tree that starts at line 31871. The visible structure is entirely made of `if_greater`, `if_member`, and `boost` nodes.

## APIs And Data Defined

- No callable source API is declared directly in this JSON chunk.
- The data API is the decision-tree schema described by `sources/llvm-project/clang-tools-extra/clangd/quality/README.md`: `if_greater` numeric predicates, `if_member` enum-set predicates, and `boost` score leaves.
- The chunk uses features defined in `quality/model/features.json`, including numeric features `NumReferences`, `NumNameInContext`, `FractionNameInContext`, `FileProximityDistanceCost`, `SemaFileProximityScore`, `SymbolScopeDistanceCost`, `SemaSaysInScope`, `IsInstanceMember`, `HadContextType`, `HadSymbolType`, `TypeMatchesPreferred`, `IsReservedName`, `IsDeprecated`, `IsImplementationDetail`, and `IsInBaseClass`.
- It also uses enum-valued features `SymbolCategory`, `ContextKind`, and `Scope`.
- The most frequent predicates in this range are `SymbolCategory`, `ContextKind`, `NumReferences`, `TypeMatchesPreferred`, `SymbolScopeDistanceCost`, `FileProximityDistanceCost`, and `NumNameInContext`.
- Visible enum members include symbol categories such as `Constructor`, `Destructor`, `Function`, `Keyword`, `Macro`, `Namespace`, `Operator`, `Type`, `Unknown`, and `Variable`; completion contexts such as `CCC_Expression`, `CCC_Statement`, `CCC_Symbol`, `CCC_SymbolOrNewName`, `CCC_TopLevel`, `CCC_Type`, member-access contexts, tag contexts, namespace contexts, preprocessor contexts, and type-qualifier contexts; and scopes including `FunctionScope`, `ClassScope`, `FileScope`, and `GlobalScope`.
- The visible leaf data contains 407 `boost` scores, with values in this range from about `-0.16001496` to `0.13433665`.

## Control Flow

At runtime this JSON is not interpreted directly by clangd. `CompletionModelCodegen.py` compiles each tree into labels and gotos in generated C++:

1. `DecisionForest.cpp` constructs an `Example` from `SymbolQualitySignals` and `SymbolRelevanceSignals`.
2. Generated `Evaluate(E)` traverses every tree in the JSON forest.
3. `if_greater` compares a numeric feature against an order-encoded threshold using `>=`.
4. `if_member` checks whether an enum feature is in a generated bitset.
5. A `boost` leaf contributes its score, and evaluation continues with the next tree.
6. `evaluateDecisionForest()` exponentiates the summed prediction with the configured base, then applies post-model adjustments for fix-its, forbidden results, keywords, and name-match multiplication.

The complete roots inside this chunk mostly start by splitting on `Scope == FunctionScope`. Function-scope paths produce small positive boosts based on `TypeMatchesPreferred`, `NumNameInContext`, and context membership. Non-function-scope paths branch heavily on reference-count thresholds, semantic file proximity, name/context overlap, scope proximity cost, and category/context combinations.

The partial tree at the beginning continues branches from a prior root and includes nuanced boosts/penalties for namespace/type categories, semantic in-scope state, proximity costs, high reference counts, reserved names, implementation details, deprecated symbols, and instance members. The final tree begins with a `FunctionScope` split and continues through `NumReferences > 7575.5`, `SemaFileProximityScore > 0.30000001192092896`, `HadSymbolType`, `TypeMatchesPreferred`, category/context sets, and penalties for deprecated or instance-member mismatches before the chunk cuts off.

## State And Data Effects

- The JSON itself has no mutable state and performs no I/O.
- Its state effect is indirect: it changes generated model code and therefore clangd completion ranking when the model is regenerated.
- Score leaves are additive within `Evaluate(E)`. In clangd ranking, the sum is converted into a multiplicative factor via `pow(Base, Evaluate(E))`.
- This chunk encodes learned ranking behavior that generally rewards strong reference counts, suitable completion contexts, function/class/file scope fits, semantic/file proximity, and preferred-type matches.
- It penalizes several visible cases, including reserved names, deprecated symbols, implementation details, instance-member/context mismatches, poor scope or file proximity, and some category/context combinations.
- Large sentinel-like thresholds such as `2147483648.0` appear on distance-cost features and should be treated as model constants, not manually normalized.

## Dependencies

- `sources/llvm-project/clang-tools-extra/clangd/quality/model/features.json` defines the feature names, numeric-vs-enum kinds, enum C++ types, and required headers.
- `sources/llvm-project/clang-tools-extra/clangd/quality/CompletionModelCodegen.py` consumes this JSON and generates the C++ `Example` class plus `Evaluate()`.
- `sources/llvm-project/clang-tools-extra/clangd/quality/CompletionModel.cmake` wires model generation into the build.
- `sources/llvm-project/clang-tools-extra/clangd/DecisionForest.cpp` maps `SymbolQualitySignals` and `SymbolRelevanceSignals` into the generated `Example` features and combines the model output into `DecisionForestScores`.
- `sources/llvm-project/clang-tools-extra/clangd/Quality.h` supplies `DecisionForestScores`, `SymbolQualitySignals::SymbolCategory`, and `SymbolRelevanceSignals::AccessibleScope`.
- `clang/Sema/CodeCompleteConsumer.h` supplies `clang::CodeCompletionContext::Kind` values used by `ContextKind`.
- Callers reach this model through clangd code completion when `CodeCompleteOptions::DecisionForest` is selected and decision forest support is compiled in.

## Risks And Invariants

- The range is not standalone JSON. It starts and ends inside top-level tree objects, so copying or validating only this chunk will fail structurally.
- The order and exact spelling of feature names and enum values must match `features.json` and the referenced C++ enum declarations. A renamed feature or enum member would break code generation.
- `if_greater` semantics are `>=`, not strict greater-than despite the operation name. Boundary values at thresholds such as `0.5`, `1.0`, `7575.5`, `281926.5`, and `2147483648.0` must preserve that behavior.
- `if_member` depends on enum bitset generation; enum cardinality and stable values matter for generated masks.
- Score magnitudes are small because many trees are summed and later exponentiated. Editing one score can still have nonlinear ranking effects after `pow(Base, score_sum)`.
- The model encodes generated/trained data, so manual local edits risk introducing ranking regressions that are hard to reason about from one branch alone.
- Some branches involve keywords even though `DecisionForest.cpp` notes keywords are outside the training dataset and are post-adjusted. Interactions between model category leaves and the explicit keyword multiplier need whole-model validation.
- Several branches use large reference thresholds and proximity costs. These depend on derived-signal scaling in `SymbolRelevanceSignals::calculateDerivedSignals()` and should not be interpreted independently of that code.

## Unresolved Cross-Chunk References

- The root and earlier predicates for the tree active at line 27932 are before this chunk.
- The remainder of the tree that starts at line 31871 continues after line 32442.
- The full forest array, including tree ordering and total score contribution across all trees, is outside this slice.
- Generated `CompletionModel.h` and `CompletionModel.cpp` are build artifacts, not present in this chunk.
- The training pipeline and training data that produced these branch thresholds and scores are not visible here.
- Runtime consumers of the final ranking decision are in clangd completion logic outside this model-data chunk.
