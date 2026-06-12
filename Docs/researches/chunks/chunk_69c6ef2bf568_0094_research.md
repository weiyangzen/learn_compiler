# Chunk Research: chunk_69c6ef2bf568_0094

Source path: `sources/llvm-project/clang-tools-extra/clangd/quality/model/forest.json`
Line range: 389525-393679

## Scope

This chunk covers a slice of clangd's serialized decision-forest model for completion-quality scoring. The range is not a standalone JSON document: it begins inside the `set` array for a `Scope` membership node that starts at line 389522 and ends inside a `boost` node whose `score` appears after line 393679.

Within the visible range, one preceding tree is completed, two complete top-level tree objects are present, and a later top-level tree begins and continues into the next chunk:

- Lines 389525-389824: tail of a tree that started before this chunk.
- Lines 389825-391151: one complete tree rooted on `FractionNameInContext > 0.5505050420761108`.
- Lines 391152-392572: one complete tree rooted on `IsDeprecated > 0.5`.
- Lines 392573-393679: prefix of one tree rooted on `FileProximityDistanceCost > 10.5`.

## APIs And Data Model

The chunk contributes model data, not callable C++ APIs. Its externally meaningful contract is the forest JSON schema consumed by clangd's quality model loader:

- `operation: "if_greater"` compares a numeric feature against a floating-point threshold and selects `then` or `else`.
- `operation: "if_member"` tests an enum-like feature against a string set and selects `then` or `else`.
- `operation: "boost"` is a leaf contribution to the candidate score. Most visible leaves include `score`; the final visible `boost` at line 393679 is incomplete in this chunk and gets its `score` on the following line.

Visible feature names are clangd completion-ranking features. The most frequent predicates in this range are `FileProximityDistanceCost` (84 uses), `NumReferences` (73), `FractionNameInContext` (56), `ContextKind` (54), `SymbolCategory` (22), `NumNameInContext` (22), and `SymbolScopeDistanceCost` (20). Less frequent features include `SemaFileProximityScore`, `HadContextType`, `Scope`, `IsDeprecated`, `HadSymbolType`, `TypeMatchesPreferred`, `IsImplementationDetail`, `SemaSaysInScope`, `IsInBaseClass`, and `IsInstanceMember`.

The visible categorical domains include:

- `Scope`: `ClassScope`, `FileScope`, `FunctionScope`, `GlobalScope`.
- `SymbolCategory`: `Constructor`, `Destructor`, `Function`, `Keyword`, `Macro`, `Namespace`, `Operator`, `Type`, `Unknown`, `Variable`.
- `ContextKind`: many `CCC_*` completion contexts, including member access, declarations, statements, symbols, namespace/type contexts, preprocessor expressions, and top-level contexts.

## Control Flow

Control flow is entirely declarative. At runtime, the scorer evaluates each tree from root to leaf:

- The first visible partial tail continues from an earlier `Scope` membership check for class/file/function scope. It then branches on name-context counts, context type availability, semantic/file proximity, scope-distance cost, symbol category, and name-in-context fractions before closing at line 389824.
- The complete tree at lines 389825-391151 first isolates high `FractionNameInContext` candidates. It gives specialized treatment to functions in expression/member-access/statement contexts, then uses context type availability, file proximity, preferred-type matches, reference counts, scope distance, semantic file proximity, scope, and context kind to reach score leaves.
- The complete tree at lines 391152-392572 first handles deprecated symbols, applying a small negative boost for most deprecated contexts and a larger negative boost for other deprecated contexts. Non-deprecated candidates branch by symbol category, scope-distance cost, semantic in-scope evidence, base-class membership, name-context count, reference count, file proximity, and context kind.
- The tree prefix at lines 392573-393679 is dominated by file proximity and scope distance. It distinguishes distant file-proximity candidates, very high scope-distance candidates, context-kind groups, symbol categories, reference-count bands, and name-in-context fractions. This tree continues beyond the chunk.

Across the visible range there are 302 `if_greater` nodes, 86 `if_member` nodes, and 388 complete visible scored leaves. Scores range from about `-2.4820363521575928` to `0.4494270384311676`, with most leaves much closer to zero.

## State And Data Effects

This chunk has no imperative side effects by itself. It is immutable model configuration checked into the source tree.

Runtime state affected by the model is the accumulated completion-quality score for a candidate. Each evaluated `boost` leaf contributes additively to the ensemble score. The predicates read candidate/context features such as proximity costs, semantic scope signals, symbol category, symbol scope, deprecation status, reference count, and type-context availability.

The data is highly order- and structure-sensitive. Reordering fields inside an object is probably harmless to a JSON parser, but moving subtrees, changing thresholds, changing enum strings, or truncating a partial tree changes scorer behavior.

## Dependencies

The chunk depends on definitions outside the requested line range:

- The JSON array/object structure surrounding the chunk determines which tree list these objects belong to.
- The chunk-opening `Scope` membership node starts before line 389525, so its feature name and operation are inherited from the previous chunk.
- The chunk-ending `boost` node at line 393679 is incomplete; its `score` and enclosing branches are in the next chunk.
- clangd's model loader must understand the operation strings `if_greater`, `if_member`, and `boost`.
- clangd's feature extractor must produce the referenced numeric and categorical features with names and enum strings matching this file exactly.

The model also depends on training-time assumptions encoded as thresholds. Common thresholds include binary-style `0.5` checks, small count bands such as `1.5`, `2.5`, `3.5`, proximity-cost bands such as `10.5`, `12.5`, `13.5`, `22.5`, and sentinel-like very large file-proximity thresholds such as `2147483648.0` visible in the complete high-`FractionNameInContext` tree.

## Risks And Invariants

- This range cannot be parsed independently as JSON because both boundaries are inside enclosing structures.
- Feature and enum names are stringly typed. A rename in clangd feature extraction without regenerating this model would silently route candidates through wrong fallback behavior or fail model loading, depending on loader validation.
- Numeric thresholds are trained model constants. Small manual edits can cause broad ranking regressions, especially for frequent predicates such as file proximity, reference count, name-context fraction, and context kind.
- The visible extreme negative leaves, including scores near `-1.287`, `-1.23778`, and `-2.48204`, indicate some branches are strong demotions. Any corruption in the predicates leading to those leaves could sharply suppress otherwise valid completions.
- The partial end leaf means a line-local audit would undercount leaves or report a dangling `boost`; the score on line 393680 must be considered by the next chunk or by a merged per-file report.

## Unresolved Cross-Chunk References

- The parent object and `Scope` `if_member` operation for the opening `set` values at lines 389525-389528 are defined immediately before this chunk.
- The enclosing forest array and any metadata around these tree objects are outside the range.
- The `score` for the final visible `boost` at line 393679 and the remainder of that tree are in the following chunk.
- The C++ code that loads this JSON, maps feature names to candidate data, and sums boosts is outside this chunk and is required to explain runtime integration.
