# Chunk Research: chunk_8d09cedf18f2_0095

Source path: `sources/llvm-project/clang-tools-extra/clangd/quality/model/forest.json`
Line range: 393680-397796

## Scope

This chunk is a non-standalone slice of clangd's generated decision-forest ranking model. It starts inside an already-open `boost` leaf at line 393680, closes that enclosing tree at line 393946, contains two complete top-level forest tree objects at lines 393947-395307 and 395308-396686, and starts another top-level tree at line 396687 that continues past the requested range.

The visible schema is the standard generated completion-model schema:

- `if_greater`: numeric feature comparison against a floating-point `threshold`, with `then` and `else` subtrees.
- `if_member`: categorical feature membership check against a `set`, with `then` and `else` subtrees.
- `boost`: leaf node with a floating-point `score` contribution.

Within this line range there are 304 visible `if_greater` operation entries, 81 visible `if_member` operation entries, and 388 visible `boost` operation entries. There are 389 visible `score` values because the first line is the `score` field of a `boost` node whose `operation` field is in the previous chunk. Visible leaf scores range from approximately `-1.7412958` to `1.3732355`.

## APIs And Data Model

The chunk defines declarative model data rather than C++ APIs. The effective API is the JSON contract consumed by `clang-tools-extra/clangd/quality/CompletionModelCodegen.py`, which generates C++ evaluation code for `CompletionModel`. In that generated runtime, `if_greater` nodes become feature getter comparisons, `if_member` nodes become enum bitmask checks, and `boost` leaves return a float contribution for the current tree.

Visible feature dependencies are:

- `NumReferences` - dominant split feature in this chunk, with 132 visible feature references and thresholds ranging from tiny popularity cutoffs such as `1.5` to very high cutoffs such as `1074118.5`.
- `FileProximityDistanceCost` - 66 visible references, repeatedly splitting around distances such as `3.5`, `7.0`, `9.5`, `10.5`, `11.5`, `12.5`, `14.5`, `15.5`, and `21.5`.
- `ContextKind` - 59 visible categorical membership tests across many code-completion contexts, including member access, expression, statement, symbol, symbol-or-new-name, top-level, type, tag, namespace, preprocessor, and qualifier contexts.
- `FractionNameInContext` - 45 visible references, usually low fractional thresholds such as `0.0294816736`, `0.0794816762`, `0.1180555522`, `0.1547619104`, `0.224999994`, `0.2583333254`, `0.4226190448`, and `0.4494949579`.
- `SymbolCategory` - 19 visible categorical tests over constructor, destructor, function, keyword, macro, namespace, operator, type, unknown, and variable categories.
- Other visible features: `SymbolScopeDistanceCost`, `HadContextType`, `NumNameInContext`, `SemaFileProximityScore`, `SemaSaysInScope`, `HadSymbolType`, `TypeMatchesPreferred`, `Scope`, and `IsDeprecated`.

The model is used by `DecisionForest.cpp`: quality and relevance signals are copied into an `Example`, `Evaluate(E)` sums tree contributions, and `pow(Base, Evaluate(E))` turns the additive prediction into a multiplicative completion-ranking boost before name-match weighting is applied.

## Control Flow

Control flow is pure decision-tree traversal. For each completion candidate, evaluation chooses one branch at every internal node until it reaches one `boost` leaf for each top-level tree. The chunk itself has no loops, mutation, calls, or side effects; all behavior is encoded by nested branch structure.

The initial partial tree tail, ending at line 393946, is already inside a parent branch from the previous chunk. The visible tail finishes logic around `Scope`, `ContextKind`, `NumReferences`, `FileProximityDistanceCost`, `NumNameInContext`, `TypeMatchesPreferred`, `FractionNameInContext`, and `SymbolCategory`. It includes branches that distinguish common scopes `{ClassScope, FileScope, FunctionScope}`, context sets such as member access and top-level/type contexts, very high reference counts around `281926.5` to `296854.0`, and name-context fractions. Because the root and parent conditions are outside the chunk, this section cannot be interpreted as an independent tree.

The complete tree at lines 393947-395307 is rooted at `NumReferences > 14372.5`. Its high-reference side further splits on reference thresholds around `15158.0`, `15677.0`, `16033.5`, `16126.0`, and `16170.5`, with file-proximity and context gates refining the score. Its lower-reference side eventually reaches `NumReferences > 1.5` and uses `SymbolCategory`, `ContextKind`, `FileProximityDistanceCost`, `HadContextType`, and `FractionNameInContext` to route sparse-reference candidates. Notable leaves include a positive `0.5196470618` for a `CCC_Symbol` path with high `FractionNameInContext` and distant file proximity, and negative leaves such as `-0.3091064394` when high references combine with specific context/type conditions.

The complete tree at lines 395308-396686 is rooted at `NumReferences > 2396.5`, then immediately gates high-reference candidates on `SymbolScopeDistanceCost > 1.0` and `> 5.0`. It uses `SymbolCategory` and `ContextKind` to separate type/statement/top-level contexts, then follows dense `NumReferences` bands such as `8200.0`, `8292.0`, `84795.5`, `104857.0`, `106632.0`, `220295.0`, `234850.0`, `241916.0`, and `269251.0`. Its lower-reference side covers the narrow `2329.5`-`2397.5` range and includes `SemaFileProximityScore`, `FractionNameInContext`, `NumNameInContext`, and context/type gates. The largest visible negative outlier in the whole chunk, `-1.7412958145`, is in this tree under `SemaFileProximityScore > 0.3000000119` and a narrow name-context fraction band.

The partial tree beginning at line 396687 is rooted at `NumReferences > 400.5`. The visible high-reference branch gates on `SymbolScopeDistanceCost > 3.0`, then handles deprecation, reference bands around `520.5`, `1720.5`, `1729.5`, `1735.5`, and `1739.5`, file proximity, sema file proximity, symbol category, and context kind. The visible low-reference branch starts at line 397768 with `NumReferences > 350.5`, `TypeMatchesPreferred > 0.5`, `NumReferences > 371.5`, and a file/name-context subtree, but the remainder of this tree is outside the chunk.

## State And Dependencies

This chunk is static model state. It does not mutate runtime state, allocate memory, read files, or call code directly. Runtime state enters only through the feature vector populated from `SymbolQualitySignals` and `SymbolRelevanceSignals`.

Important upstream dependencies include:

- `sources/llvm-project/clang-tools-extra/clangd/quality/model/features.json`, which declares feature names and whether each feature is numeric or enum.
- `sources/llvm-project/clang-tools-extra/clangd/quality/CompletionModelCodegen.py`, which defines the expected JSON operations and converts this forest into generated C++.
- `sources/llvm-project/clang-tools-extra/clangd/DecisionForest.cpp`, which maps clangd quality/relevance data into generated `Example` setters and post-processes the score.
- `sources/llvm-project/clang-tools-extra/clangd/Quality.h` and clang sema completion context enums, which define `SymbolCategory`, `Scope`, and `ContextKind` value spaces used by `if_member` sets.

The chunk relies on exact feature scaling. For example, boolean-like features such as `HadContextType`, `HadSymbolType`, `TypeMatchesPreferred`, `SemaSaysInScope`, and `IsDeprecated` are split at `0.5`; distance-cost features use learned numeric cost thresholds; and `SymbolScopeDistanceCost` includes the sentinel-like threshold `2147483648.0` in the complete tree beginning at line 395308.

## Risks And Invariants

- The JSON is generated model data. Manual edits can preserve syntax while silently changing completion ranking quality.
- Tree structure is positional and brace-sensitive. This chunk starts and ends inside nested objects, so chunk-local validation cannot prove full-file JSON validity or full-tree semantics.
- Feature-name drift between this file, `features.json`, generated `Example` getters/setters, and `DecisionForest.cpp` would break or misroute branches.
- Enum-set drift is risky. New or renamed `ContextKind`, `Scope`, or `SymbolCategory` values will fall through the `else` path of membership tests unless the generated feature encoding is updated consistently.
- Threshold semantics depend on unchanged feature extraction. Any change to reference-count scaling, file/scope proximity calculation, sema proximity scoring, or context-word matching can invalidate the learned splits.
- Outlier leaves make branch-routing bugs high impact. The visible range includes strong negative leaves such as `-1.7412958145` and strong positive leaves such as `1.3732354641`, so a single incorrect comparison or enum encoding can materially reorder candidates.
- `if_greater` is named as a strict comparison in the JSON, but the code generator emits an order-encoded comparison against the threshold for generated C++; reviewers should preserve generator semantics when reasoning about exact boundary behavior.

## Unresolved Cross-Chunk References

- Lines before 393680 contain the parent path and `operation` field for the `score: -0.0057593388` leaf at the start of this chunk. The root and earlier branch predicates for the tree ending at line 393946 are outside this chunk.
- Lines after 397796 complete the `else` branch opened at line 397796 and the rest of the top-level tree that begins at line 396687. Final outcomes for the `TypeMatchesPreferred > 0.5`, `NumReferences > 371.5`, `FileProximityDistanceCost > 10.5`, and `FractionNameInContext <= 0.224999994` path are not visible in this chunk.
- The full forest array delimiters, model metadata/provenance, and many adjacent tree objects are outside this range.
- The generated `CompletionModel` files are not part of this JSON slice. Exact generated labels, fall-through layout, and cumulative forest score require running or inspecting the code generation output.
