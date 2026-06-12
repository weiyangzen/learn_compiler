# Chunk Research: chunk_faa6951ff081_0076

Source: `sources/llvm-project/clang-tools-extra/clangd/quality/model/forest.json`
Line range: 319325-323284

## Scope

This chunk is a slice of clangd's generated code-completion ranking decision forest data. It is JSON model input, not executable code. The file is a top-level array of decision trees; each tree is traversed for a completion candidate and contributes one leaf `boost` score to the final relevance/quality score.

The chunk boundaries do not align exactly with tree boundaries:

- Lines 319325-319753 finish a tree that began before this chunk. The first visible line is inside a `ContextKind` membership set opened at line 319321.
- Lines 319754-322516 contain one complete top-level tree rooted on `TypeMatchesPreferred`.
- Lines 322517-323284 begin the next top-level tree rooted on `NumNameInContext`; this tree continues past the chunk and ends after the visible `IsInBaseClass` split.

## APIs and Data Shape

The visible JSON uses the standard forest schema described by `clangd/quality/README.md` and consumed by `clangd/quality/CompletionModelCodegen.py`:

- `if_greater`: numeric feature comparison against `threshold`. The generated code uses `E.get<Feature>() >= threshold`.
- `if_member`: enum feature membership test against a `set` of enum names. The generated code turns these names into enum-bit masks and checks `E.get<Feature>()`.
- `boost`: leaf node containing the `score` returned by that tree path.

This chunk contains 733 operation nodes:

- 285 `if_greater` numeric splits.
- 79 `if_member` enum membership splits.
- 369 `boost` leaves.

Feature usage visible in this range:

- Heavy numeric features: `FractionNameInContext` (95 splits), `NumReferences` (44), `NumNameInContext` (35), `FileProximityDistanceCost` (33), `SymbolScopeDistanceCost` (16), `SemaFileProximityScore` (13), `TypeMatchesPreferred` (9), `HadContextType` (9), `HadSymbolType` (8).
- Boolean-like numeric features tested at `0.5`: `IsDeprecated`, `IsReservedName`, `IsImplementationDetail`, `IsInBaseClass`, `IsInstanceMember`, `IsNameInContext`, `SemaSaysInScope`, `HadContextType`, `HadSymbolType`, `TypeMatchesPreferred`.
- Enum features: `ContextKind` (40 membership splits), `SymbolCategory` (25), and `Scope` (14).

The enum values referenced include many `clang::CodeCompletionContext::Kind` names such as `CCC_Symbol`, `CCC_SymbolOrNewName`, `CCC_DotMemberAccess`, `CCC_ArrowMemberAccess`, `CCC_Type`, `CCC_Statement`, `CCC_Expression`, `CCC_TopLevel`, and related tag/expression contexts. `SymbolCategory` sets include categories such as `Function`, `Keyword`, `Macro`, `Namespace`, `Type`, `Unknown`, `Variable`, `Constructor`, `Destructor`, and `Operator`. `Scope` sets include scope classes defined by `SymbolRelevanceSignals::AccessibleScope`.

## Control Flow

The model control flow is purely tree traversal. Each internal node chooses exactly one child; each reached `boost` leaf contributes one score for that top-level tree.

The first visible partial tree tail continues from earlier predicates involving `FractionNameInContext`, `HadSymbolType`, and `NumNameInContext`. At the chunk start, a `ContextKind` set containing non-arrow contexts maps to a small negative boost around `-0.0087555`; the complementary path distinguishes `CCC_ArrowMemberAccess` and `SemaFileProximityScore >= 0.800000011920929`, yielding positive boosts for arrow-member contexts and mixed small positive/negative boosts elsewhere. This tail also includes `IsReservedName >= 0.5` producing a comparatively large positive score `0.8330191969871521`, and an `IsInBaseClass` path that can emit `0.4623119533061981`.

The complete tree at lines 319754-322516 is rooted by `TypeMatchesPreferred >= 0.5`. Its true branch first checks whether `ContextKind` is exactly `CCC_Symbol`, then uses `NumReferences`, `SymbolCategory`, `SemaFileProximityScore`, context-name matching, proximity costs, scope distance, and scope membership. The false side and deeper branches further partition by popularity/reference counts, lexical/context match fractions, file proximity distance, semantic proximity, and categories. This tree has many small boosts near zero, several moderate penalties, and one strong negative leaf:

- Minimum visible score: `-3.190878391265869` at lines 321175-321179, under a branch gated by low/medium reference-count and context/proximity conditions.
- Other notable penalties include `-0.6803434491157532` at lines 319977-319981 and `-0.6627768874168396` at lines 320017-320021.
- Most positive leaves in the complete tree are modest, generally below `0.2`.

The tree beginning at lines 322517-323284 is rooted by `NumNameInContext >= 0.5`. The early true branch gives a near-neutral positive boost `0.0017496675718575716` for a broad set of non-symbol contexts. The other branches split on `NumReferences`, `ContextKind`, `IsDeprecated`, `SymbolCategory`, `SymbolScopeDistanceCost`, `FractionNameInContext`, `FileProximityDistanceCost`, `IsImplementationDetail`, and `IsInBaseClass`. The chunk ends immediately after an `IsInBaseClass >= 0.5` predicate is opened, so its child scores are outside the requested range.

Several branches use `SymbolScopeDistanceCost` thresholds of `2147483648.0`. These act as sentinel-style comparisons for extremely large or effectively unavailable scope-distance costs in the generated numeric model.

## State and Dependencies

The chunk has no mutable runtime state by itself. Its state is declarative model data interpreted through generated inference code.

Runtime inputs are feature values in the generated completion-model example class. These feature values originate from clangd quality/relevance signal collection, including:

- `SymbolQualitySignals` for symbol category, reference counts, deprecation, reserved names, implementation-detail status, and related quality data.
- `SymbolRelevanceSignals` for context kind, accessible scope, file proximity, semantic proximity, preferred type matching, name-in-context measures, and scope distance.
- `clang::CodeCompletionContext::Kind` enum values from Sema/code-completion context.

Build/codegen dependencies visible from nearby files:

- `clang-tools-extra/clangd/quality/model/features.json` defines the feature names, numeric/enum kinds, C++ enum types, and required headers.
- `clang-tools-extra/clangd/quality/CompletionModelCodegen.py` compiles this JSON into generated C++ labels, getters, threshold comparisons, enum bit masks, and `boost` returns.
- `clang-tools-extra/clangd/quality/CompletionModel.cmake` wires `forest.json` and `features.json` into generated decision-forest sources.
- `clang-tools-extra/clangd/DecisionForest.cpp` fills the generated example object from clangd relevance/quality signals before evaluation.

## Risks

- The chunk is boundary-sensitive. It starts inside an enum set and ends inside a nested branch, so parsing or editing only this range as standalone JSON would be invalid.
- Feature and enum names must remain synchronized with `features.json`, `Quality.h`, and `clang/Sema/CodeCompleteConsumer.h`. A renamed enum value or missing feature getter would break model code generation.
- The generated `if_greater` operation is documented and generated as `>=`, not strict greater-than. Reinterpreting threshold equality differently would change ranking.
- Sentinel-sized thresholds such as `2147483648.0` depend on consistent float ordering/encoding in the generator and runtime. They are likely intentional but easy to misread as ordinary learned cutoffs.
- Score magnitudes are uneven. The strong `-3.190878391265869` leaf in this chunk can dominate many small positive leaves from other trees, so accidental path changes in this area may have visible ranking impact.
- Because this is generated/model data, hand edits are risky unless the source training/export pipeline is also updated or the generated C++ output is regenerated consistently.

## Unresolved Cross-Chunk References

- The predicates that lead into the first visible `ContextKind` set are above line 319325. The visible tail cannot fully explain when that subtree is reached without the previous chunk.
- The top-level tree that ends at line 319753 begins before this chunk; its root feature and earlier branch conditions are outside the requested range.
- The tree starting at line 322517 continues beyond line 323284. The child outcomes of the visible `IsInBaseClass >= 0.5` node, and the remainder of the tree's score distribution, are in the next chunk.
- Any per-file accounting of total tree count, total forest score range, or merged behavior requires neighboring chunks and the full `forest.json`.
