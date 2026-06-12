# Chunk Research: chunk_0c6faa40f4a1_0088

Source: `sources/llvm-project/clang-tools-extra/clangd/quality/model/forest.json`
Line range: 366051-369958

## Scope

This chunk is part of clangd's serialized code-completion ranking forest. It contains JSON decision-tree nodes using the local model schema:

- `operation: "if_greater"` compares a numeric or boolean-like feature against `threshold`.
- `operation: "if_member"` checks an enum/string feature against a `set`.
- `operation: "boost"` is a leaf contribution with a numeric `score`.

The requested range does not align to complete source-file structure. It starts inside the tail of a tree, contains two complete tree roots at lines 366142 and 367420, starts another root at line 368713, and ends inside that root's nested `ContextKind` membership set.

## APIs And Data Shape

No callable API is implemented in this chunk; it is static JSON model data consumed by clangd's model evaluator. The visible schema depends on an evaluator that can dispatch `if_greater`, `if_member`, and `boost`, and on feature extraction code that supplies the named features.

Visible operation counts in the chunk:

- `boost`: 385 leaves
- `if_greater`: 315 numeric/threshold branches
- `if_member`: 67 enum membership branches

Visible feature usage:

- `NumReferences`: 107
- `FileProximityDistanceCost`: 76
- `FractionNameInContext`: 51
- `ContextKind`: 49
- `SymbolScopeDistanceCost`: 35
- `SymbolCategory`: 15
- `SemaFileProximityScore`: 11
- `HadContextType`: 10
- `NumNameInContext`: 8
- `HadSymbolType`: 7
- `Scope`: 3
- `IsInstanceMember`: 3
- `TypeMatchesPreferred`: 2
- `SemaSaysInScope`: 2
- `IsReservedName`: 1
- `IsNameInContext`: 1
- `IsInBaseClass`: 1

Visible leaf scores range from `-1.3367421627044678` to `0.900870144367218`.

## Control Flow

The data encodes nested decision-tree control flow. Each non-leaf node selects exactly one of `then` or `else`, and the selected leaf returns a boost contribution.

The first visible section, lines 366051-366141, is the end of a tree whose root and parent predicates are outside this chunk. Its visible paths refine on `FractionNameInContext`, `NumReferences`, `ContextKind`, and `SymbolScopeDistanceCost`, including very large `NumReferences` thresholds around `236336.5` and `286067.5`.

The tree rooted at line 366142 starts with:

- `IsNameInContext > 0.5`
- then `FractionNameInContext > 0.03637566417455673`
- then context/category/proximity splits such as `ContextKind`, `SymbolCategory`, `FileProximityDistanceCost`, `NumNameInContext`, `IsInstanceMember`, `IsInBaseClass`, `HadContextType`, and `SemaFileProximityScore`.

This tree heavily models whether the completion name appears in surrounding context and combines that with locality, semantic context, symbol kind, and reference counts. It includes both strong positive and negative leaves, including a visible positive `0.900870144367218` and several negative penalties for specific high-context or low-fit paths.

The tree rooted at line 367420 starts with:

- `TypeMatchesPreferred > 0.5`
- if true, a small context-sensitive positive boost for `CCC_Symbol` versus other contexts
- if false, a larger set of branches over `FileProximityDistanceCost`, `NumReferences`, `SymbolCategory`, `ContextKind`, `Scope`, `HadContextType`, `HadSymbolType`, and semantic proximity features

This tree appears to compensate for missing preferred-type match by looking at popularity, proximity, namespace/symbol category, and context kind. The strongest visible penalty in the chunk, `-1.3367421627044678`, is inside this tree.

The tree rooted at line 368713 starts with a long sequence of `NumReferences` thresholds beginning at `14372.5`, then refines with `FileProximityDistanceCost`, `HadContextType`, `SymbolCategory`, `ContextKind`, `SymbolScopeDistanceCost`, `SemaFileProximityScore`, and `HadSymbolType`. This tree is incomplete in the requested chunk and continues after line 369958.

## State

All state in this chunk is immutable model state:

- numeric thresholds for feature comparisons
- enum/string membership sets for `ContextKind`, `SymbolCategory`, and `Scope`
- floating-point boost scores at leaves

There is no runtime mutation, no local variables, and no side effects in the JSON itself. Runtime state is supplied externally by the model evaluator as a feature vector for a completion candidate and request context.

Sentinel-like values are visible. In particular, `SymbolScopeDistanceCost` is compared against `2147483648.0` in multiple places, which likely represents an out-of-scope, unknown, or saturated distance value as understood by the consumer.

## Dependencies

Visible dependencies are data-contract dependencies rather than imports:

- The model evaluator must support the three visible operations: `if_greater`, `if_member`, and `boost`.
- Feature extraction must provide compatible names and value domains for `NumReferences`, `FileProximityDistanceCost`, `FractionNameInContext`, `ContextKind`, `SymbolScopeDistanceCost`, `SymbolCategory`, `SemaFileProximityScore`, `HadContextType`, `NumNameInContext`, `HadSymbolType`, `Scope`, `IsInstanceMember`, `TypeMatchesPreferred`, `SemaSaysInScope`, `IsReservedName`, `IsNameInContext`, and `IsInBaseClass`.
- Enum/string domains must include visible `ContextKind` values such as `CCC_ArrowMemberAccess`, `CCC_ClassOrStructTag`, `CCC_ClassStructUnion`, `CCC_DotMemberAccess`, `CCC_EnumTag`, `CCC_Expression`, `CCC_Namespace`, `CCC_Other`, `CCC_ParenthesizedExpression`, `CCC_PreprocessorExpression`, `CCC_Statement`, `CCC_Symbol`, `CCC_SymbolOrNewName`, `CCC_TopLevel`, `CCC_Type`, `CCC_TypeQualifiers`, and `CCC_UnionTag`.
- `SymbolCategory` values visible here include `Constructor`, `Destructor`, `Function`, `Keyword`, `Macro`, `Namespace`, `Operator`, `Type`, `Unknown`, and `Variable`.
- `Scope` values visible here include `ClassScope`, `FileScope`, and `FunctionScope`.

## Risks

- The chunk boundaries are structural hazards for manual editing or review: the first visible node has parents before line 366051, and the final visible node is unfinished after line 369958.
- The data is generated-looking and deeply nested; hand edits risk breaking JSON balance, branch semantics, or learned model calibration.
- Repeated thresholds near each other, such as close `NumReferences` cutoffs and many `FileProximityDistanceCost` cutoffs, are likely learned split points. Rounding or deduplicating them could change ranking behavior.
- The sentinel comparison `SymbolScopeDistanceCost > 2147483648.0` depends on exact producer/evaluator agreement. If the feature extractor changes sentinel encoding, these branches may invert or become dead.
- Small leaf scores are common, but the chunk also contains high-magnitude boosts. Any parser or loader that truncates float precision could affect ranking in accumulated forest output.

## Unresolved Cross-Chunk References

- The parent conditions for lines 366051-366141 are outside the requested range, so the exact entry predicates for that visible tail are unresolved here.
- The tree beginning at line 368713 continues beyond line 369958; the remainder of its final `ContextKind` branch and downstream leaves are unresolved in this chunk.
- The surrounding JSON array/object delimiters are outside or only partially visible, so whole-file validity cannot be established from this chunk alone.
- The semantic meanings and value ranges of feature names are not defined in this JSON chunk; they must be resolved from clangd's completion-quality feature extraction and model evaluation code.
