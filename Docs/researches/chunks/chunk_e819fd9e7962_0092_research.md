# Chunk Research: chunk_e819fd9e7962_0092

Source: `sources/llvm-project/clang-tools-extra/clangd/quality/model/forest.json`
Line range: 381350-385463

## Scope

This chunk is a mid-file slice of clangd's generated JSON ranking forest. It does not declare callable APIs, classes, or functions. Its "API" surface is the model schema consumed by clangd quality code: JSON objects with `operation` values such as `if_greater`, `if_member`, and `boost`, plus model feature names, thresholds, membership sets, and numeric leaf scores.

The chunk starts inside a `ContextKind` membership set opened before line 381350 and ends inside an `else` object whose leaf appears on following lines. It is therefore not a standalone JSON subtree; it is a partial view of several adjacent decision-tree fragments.

## Visible Operations and Data Shape

- `boost` leaf operations: 392 visible leaves. These are terminal score contributions used by the ensemble.
- `if_greater` branch operations: 309 visible numeric threshold predicates.
- `if_member` branch operations: 79 visible categorical membership predicates.
- Numeric thresholds span tiny name-context fractions such as `0.02948167361319065` through a sentinel-like `2147483648.0`.
- The `2147483648.0` threshold appears 6 times, always on `SymbolScopeDistanceCost`, and appears to distinguish unreachable/unknown or effectively unbounded scope-distance states from ordinary finite costs.

## Features and State

The most common feature dependencies in this slice are:

- `FractionNameInContext` (88 tests) and `NumNameInContext` (25 tests), which encode how strongly the candidate name appears in the local completion context.
- `NumReferences` (53 tests), with both small thresholds (`0.5`, `1.5`, `2.5`, `14.0`) and very large popularity thresholds (`7917.0`, `9027.5`, `10082.5`, `71820.5`).
- `FileProximityDistanceCost` (50 tests) and `SemaFileProximityScore` (16 tests), which combine coarse file-distance buckets and semantic file proximity.
- `ContextKind` (50 membership tests), with values such as `CCC_Symbol`, `CCC_SymbolOrNewName`, `CCC_Type`, `CCC_Statement`, `CCC_ClassOrStructTag`, member-access contexts, namespace contexts, and preprocessor/expression contexts.
- `SymbolCategory` (21 membership tests), commonly grouping `Constructor`, `Destructor`, `Function`, `Keyword`, `Macro`, `Namespace`, `Operator`, `Type`, `Unknown`, and `Variable`.
- Secondary boolean or near-boolean state includes `HadContextType`, `HadSymbolType`, `TypeMatchesPreferred`, `SemaSaysInScope`, `IsInBaseClass`, `IsImplementationDetail`, `IsReservedName`, `IsInstanceMember`, and `IsDeprecated`.
- `Scope` membership checks distinguish `FileScope`, `FunctionScope`, `ClassScope`, and `GlobalScope`.

All state is read-only model input. The JSON does not mutate state; control flow selects a score contribution from the encoded tree based on candidate features supplied by clangd's completion-ranking runtime.

## Control Flow

Control flow is a nested decision tree:

- Numeric branches use `if_greater` with a `feature`, `threshold`, `then`, and `else`.
- Categorical branches use `if_member` with a `feature`, a `set`, `then`, and `else`.
- Leaves use `boost` with a floating-point `score`.

Early in the visible range, a high-reference-count path begins around `NumReferences > 10295.5` and then checks `ContextKind` membership in `CCC_Statement`, `CCC_TopLevel`, and `CCC_Type`. In a `CCC_Type` context, `FileProximityDistanceCost > 14.5` gives a positive `0.16839613020420074` boost; otherwise it gives a negative `-0.10649281740188599` boost.

The next major visible subtree handles `NumReferences` bands around `7917.0`, `9027.5`, `9336.0`, `10082.5`, and `10145.5`. For constructor/destructor/keyword/operator/type/unknown symbols in symbol or type contexts, this path mixes popularity, file proximity, scope distance, and context-type availability. One narrow branch with `HadContextType > 0.5`, `NumReferences > 8884.0`, `NumReferences > 8905.5`, and `19.5 < FileProximityDistanceCost <= 20.5` produces the largest visible positive score, `1.150951862335205`.

A standalone-looking tree begins at line 383298 with `Scope` in `FileScope` or `FunctionScope`, then partitions by `FileProximityDistanceCost`. It heavily uses name-in-context fractions and symbol scope distance. This tree contains the strongest visible penalty: when `TypeMatchesPreferred > 0.5` along the current branch, it emits `-1.8925219774246216`.

Later branches emphasize low-reference and close-context behavior. Examples include:

- `NumReferences` around `17.5`, `20.5`, and `234.0` combined with `FractionNameInContext > 0.6333333253860474`, including a strong positive `0.8656002283096313` when references fall in a narrow band.
- `ContextKind == CCC_SymbolOrNewName` with broad `SymbolCategory` membership, producing a positive `0.4325912892818451`.
- `ContextKind == CCC_ClassOrStructTag` with common declaration-like symbol categories, producing `0.18709826469421387`; otherwise that visible branch emits `-0.11096404492855072`.

## Dependencies

This data depends on the clangd completion-quality model schema and on the runtime feature extractor that supplies exact feature names and enum string values. Any consumer must understand:

- Operation names: `if_greater`, `if_member`, `boost`.
- Numeric feature semantics and units for reference counts, proximity costs, context-name fractions, and boolean indicators encoded as thresholds around `0.5`.
- Enum domains for `ContextKind`, `SymbolCategory`, and `Scope`.
- Ensemble aggregation semantics outside this chunk, since this chunk only contributes individual tree leaves and not final scoring logic.

## Risks and Maintenance Notes

- The file is generated model data, so manual edits are high risk. Small changes to thresholds, enum strings, or nesting can silently alter completion ranking behavior.
- The visible slice is not valid standalone JSON because it begins and ends inside larger structures. Chunk-level tooling must not attempt to parse only this line range as a complete document.
- The large `SymbolScopeDistanceCost` threshold `2147483648.0` likely has sentinel meaning. If feature extraction changes its sentinel value or numeric type, branches in this chunk could flip.
- Several high-magnitude scores are narrow and branch-sensitive, especially `1.150951862335205`, `0.8656002283096313`, `0.4325912892818451`, `-1.8925219774246216`, `-0.7067705988883972`, and `-0.6463026404380798`. These dominate ordinary small boosts and should be preserved exactly.
- Floating-point values have many significant digits. Reformatters or JSON serializers that round scores or thresholds could change model behavior.

## Unresolved Cross-Chunk References

- The parent `if_member` object for the `ContextKind` set visible at lines 381350-381354 begins before this chunk, so the report cannot fully identify its enclosing predicate path.
- The `else` object open at line 385463 resolves after this chunk, so its score and subsequent sibling branches must be read from the next chunk.
- The ensemble-level array boundaries, tree identities, and final aggregation behavior are outside this chunk. A merged per-file report should connect these local subtrees to the surrounding forest structure and clangd code that loads `forest.json`.
