# Chunk Research: chunk_3c8581d988c7_0067

Source: `sources/llvm-project/clang-tools-extra/clangd/quality/model/forest.json`
Line range: 283797-287410

## Scope

This chunk covers a middle slice of clangd's code-completion quality forest model. The content is serialized decision-tree JSON, not executable C++ code. The visible API is the model schema consumed by clangd's ranking model evaluator:

- `operation: "if_greater"` compares a numeric feature against `threshold` and chooses `then` or `else`.
- `operation: "if_member"` checks whether an enum/string-valued feature is in `set`.
- `operation: "boost"` is a leaf contribution with a numeric `score`.

Within this range there are 289 `if_greater` nodes, 60 `if_member` nodes, and 347 visible `boost` leaves. Visible leaf scores range from `-1.538496494293213` to `1.1575425863265991`.

## Control Flow

The range begins inside an already-open tree branch. The immediate visible entry is the `else` side of a prior `SymbolScopeDistanceCost > 1.0` check. From the preceding visible context, this branch is already constrained by a `SymbolCategory` membership set, by a `ContextKind` non-membership path, and by `FileProximityDistanceCost <= 5.5`. The first visible sub-branch then refines by `NumReferences > 16.5`, `NumReferences > 17.5`, `FractionNameInContext`, and additional `NumReferences` thresholds, producing small positive boosts near `0.106`/`0.108`, mild negative boosts, and one stronger `FileProximityDistanceCost > 4.5` penalty of `-0.41770097613334656`.

That first partial tree closes at line 284240. Its later visible control flow includes a `SemaFileProximityScore > 0.800000011920929` branch that mostly penalizes candidates, plus a broad `ContextKind` fallback that ends with near-zero boosts (`0.0002878682571463287` or `-0.002118696691468358`).

A complete tree starts at line 284241 with root:

- `SemaFileProximityScore > 0.30000001192092896`

If the root is false, the tree returns a near-zero penalty `-0.0004315527621656656` at line 286821. If true, it first gives highly referenced symbols (`NumReferences > 600.5`) a small positive boost `0.0093486737459898`; otherwise it divides by `ContextKind`, `SymbolCategory`, `Scope`, and locality/type features.

The root-true path has several major regions:

- Tag/namespace/top-level-like contexts (`CCC_ClassOrStructTag`, `CCC_EnumTag`, `CCC_Namespace`, `CCC_SymbolOrNewName`, `CCC_TopLevel`, `CCC_UnionTag`) are mainly shaped by `FractionNameInContext`, `SymbolScopeDistanceCost`, `FileProximityDistanceCost`, `Scope`, and `SemaFileProximityScore`. This branch contains moderate penalties such as `-0.32694023847579956` and positive locality/context boosts such as `0.10438854247331619`.
- `Namespace` and `Variable` symbol categories get separate handling for `IsInstanceMember`, `ContextKind`, and file/scope distance. The `Variable` branch contains strong penalties for suspicious combinations, including `-0.48633357882499695`, `-0.6505228281021118`, and `-0.4887821674346924`, but also positive leaves for favorable proximity and context matches.
- Later branches emphasize type/context availability (`HadSymbolType`, `HadContextType`, `TypeMatchesPreferred`), semantic scope (`SemaSaysInScope`), and extreme reference-count buckets. This includes the largest positive visible score in the chunk, `1.1575425863265991`, for an implementation-detail path with low references and a narrow file-proximity bucket, and the largest visible penalty, `-1.538496494293213`, for a nearby branch around `FileProximityDistanceCost > 7.5`.
- Very high `NumReferences` thresholds are present (`7779.5`, `8458.0`, `11877.5`, `62576.5`, `85554.5`), indicating special treatment for ubiquitous symbols. These paths mix small-to-moderate positive and negative boosts depending on context, type information, and distance.

A new tree starts at line 286824 with root:

- `NumNameInContext > 0.5`

This tree is incomplete in the requested range. The visible portion first narrows by `ContextKind` to class/tag/expression/type-like contexts, then special-cases `SymbolCategory == Constructor`. Non-constructor paths branch through `FileProximityDistanceCost > 34.5`, `Scope`, `IsImplementationDetail`, `SemaFileProximityScore`, `HadContextType`, `ContextKind`, `FractionNameInContext`, and `TypeMatchesPreferred`. Visible leaves in this partial tree range from `-0.15823285281658173` to `0.3246951401233673`. The chunk ends mid-node at line 287410 inside a `FileProximityDistanceCost > 24.5` branch, before that branch's leaf values are visible in-range.

## State and Data

No mutable runtime state is introduced in this file. The state is declarative model data: nested predicates and numeric leaf contributions. Evaluation state is external to this JSON and consists of the feature vector for a completion candidate plus the forest evaluator's accumulated score.

Features referenced in this chunk include:

- Frequency/context features: `NumReferences`, `NumNameInContext`, `FractionNameInContext`, `IsNameInContext`
- Locality/scope features: `FileProximityDistanceCost`, `SymbolScopeDistanceCost`, `SemaFileProximityScore`, `SemaSaysInScope`, `Scope`
- Type/context features: `HadContextType`, `HadSymbolType`, `TypeMatchesPreferred`, `ContextKind`
- Symbol attributes: `SymbolCategory`, `IsInstanceMember`, `IsImplementationDetail`, `IsDeprecated`, `IsReservedName`

The most frequently used numeric split features in this slice are `NumReferences` (77 uses), `FractionNameInContext` (71), and `FileProximityDistanceCost` (49). The most frequent membership features are `ContextKind` (33) and `SymbolCategory` (20).

## Dependencies

This chunk depends on clangd's completion-ranking feature extraction using the exact feature names and enum/string values serialized here. Important visible enum domains are:

- `ContextKind`: values such as `CCC_ArrowMemberAccess`, `CCC_DotMemberAccess`, `CCC_Expression`, `CCC_Statement`, `CCC_Symbol`, `CCC_SymbolOrNewName`, `CCC_TopLevel`, `CCC_Type`, and tag/qualifier variants.
- `SymbolCategory`: `Constructor`, `Destructor`, `Function`, `Keyword`, `Macro`, `Namespace`, `Operator`, `Type`, `Unknown`, `Variable`.
- `Scope`: `ClassScope`, `FileScope`, `FunctionScope`, `GlobalScope`.

The JSON also depends on the evaluator preserving floating-point thresholds exactly enough for generated-tree behavior, especially common binary thresholds such as `0.5`, semantic proximity thresholds `0.30000001192092896` and `0.800000011920929`, and many fractional name-context thresholds.

## Risks

- The chunk starts and ends in the middle of tree structure, so local reasoning cannot fully determine the path predicates entering line 283797 or the leaves following line 287410.
- Many branches differ by small threshold changes and small boost values. Manual edits would be high risk because a syntactically valid change can silently alter ranking behavior.
- Some visible leaves have unusually large magnitude relative to nearby branches (`-1.538496494293213`, `1.1575425863265991`, `-0.6505228281021118`). These are likely intentional trained-model outputs, but they are hotspots for ranking regressions if feature semantics change.
- Repeated enum membership sets omit or include nearby `ContextKind` values in ways that are hard to audit manually. Changes to enum serialization or feature defaults could redirect candidates to very different leaves.
- The tree uses extreme `NumReferences` thresholds, so integer precision and feature normalization must remain compatible with the training-time representation.

## Unresolved Cross-Chunk References

- The parent predicates before line 283797 are outside this chunk. Visible context shows this range is nested under prior `SymbolCategory`, `ContextKind`, `FileProximityDistanceCost`, and `SymbolScopeDistanceCost` decisions, but the full root-to-entry path belongs to the previous chunk.
- The tree that starts at line 286824 continues beyond line 287410. The requested range stops at the `then` side of `FileProximityDistanceCost > 24.5`, so the final leaves and subsequent sibling branches must be resolved from the next chunk.
- The file-level forest array, model metadata, feature definitions, and evaluator implementation are outside this chunk. This report only covers the serialized decision logic visible in the specified line range.
