# Chunk Research: chunk_c3d26cf2a8ff_0080

Source path: `sources/llvm-project/clang-tools-extra/clangd/quality/model/forest.json`
Line range: 335236-339159

## Scope

This chunk is a middle slice of clangd's generated-style code-completion decision forest. It is JSON model data, not C++ or Python source. The visible nodes are parts of top-level decision-tree objects inside the outer `forest.json` array.

The requested range begins inside the `else` arm of a tree that starts before this chunk and ends inside a `"set"` array for a `Scope` membership test in another tree that continues after this chunk. The visible top-level boundaries are:

- One tree starts before this chunk at line 334505 and ends at line 335876.
- The next tree spans lines 335877-337259 and is fully visible in the requested range.
- The following tree spans lines 337260-338637 and is fully visible in the requested range.
- The next tree starts at line 338638 and continues after this chunk to line 339936.
- The slice ends before the full membership set and both branches for the active `Scope` node are visible.

Within lines 335236-339159, the visible operation counts are 366 `boost` leaves, 285 `if_greater` numeric branches, and 77 `if_member` enum branches. The score leaves in this range span approximately `-2.90056` to `0.644621`, with most local leaves much closer to zero.

## APIs And Data Defined

This chunk does not define callable APIs directly. It contributes model data consumed by `sources/llvm-project/clang-tools-extra/clangd/quality/CompletionModelCodegen.py`, which emits generated C++ evaluation functions and the public `float Evaluate(const Example&)` API for clangd completion scoring.

The visible JSON nodes use the decision-forest schema documented in `sources/llvm-project/clang-tools-extra/clangd/quality/README.md`:

- `if_greater` nodes compare a numeric feature against a floating-point threshold.
- `if_member` nodes test whether an enum feature belongs to a listed set.
- `boost` nodes are leaves containing the tree's score contribution.

The features referenced in this slice are all declared in `model/features.json`. The most frequent visible feature tests are:

- `FractionNameInContext`, `NumNameInContext`, and `IsNameInContext`, measuring name/context matching.
- `NumReferences`, measuring symbol popularity.
- `FileProximityDistanceCost` and `SemaFileProximityScore`, measuring file locality and semantic proximity.
- `SymbolScopeDistanceCost`, `Scope`, and `SemaSaysInScope`, measuring scope and semantic visibility.
- `ContextKind`, classifying the code-completion context such as expression, statement, namespace, type, symbol, member access, and tag contexts.
- `SymbolCategory`, classifying completion candidates such as function, variable, macro, namespace, type, constructor, destructor, operator, keyword, and unknown.
- `HadContextType`, `HadSymbolType`, and `TypeMatchesPreferred`, modeling type information availability and matching.
- Smaller numbers of tests for `IsImplementationDetail`, `IsInstanceMember`, `IsReservedName`, `IsInBaseClass`, and `IsDeprecated`.

The enum-valued nodes use `ContextKind`, `SymbolCategory`, and `Scope`. Their string values must match the enum labels expected by the generated code and the headers named in `features.json`, notably `Quality.h` and `clang/Sema/CodeCompleteConsumer.h`.

## Control Flow

At runtime this JSON is not interpreted directly by clangd. The model compiler lowers each tree to C++ control flow:

- A generated `EvaluateTreeN(const Example &E)` function is emitted for each top-level tree.
- `if_greater` becomes a branch on `E.getFeature() >= encoded_threshold`.
- `if_member` becomes a bit-mask membership test against the enum feature value.
- The code generator emits false branches as fall-through labels and true branches as `goto` jumps.
- A `boost` leaf returns that tree's score contribution.
- The generated public `Evaluate()` function sums all tree scores into a single completion quality score.

Chunk-local control flow is therefore the nested binary-tree routing encoded by `then` and `else` objects. The visible trees heavily gate candidate scoring on whether the proposed completion name appears in context, how many references the symbol has, whether it is in or near scope, whether semantic type information exists, and whether the current completion context is expression-like, symbol-like, namespace-like, type-like, or member-access-like.

The beginning of the chunk is already in a false branch selected after earlier tests including `SymbolScopeDistanceCost` and `SemaFileProximityScore` immediately above the range. The end of the chunk is inside the false side of an `if_greater` path in the tree that starts at line 338638; its active node is a `Scope` membership test whose set and children continue after line 339159.

## State And Data Effects

The JSON has no mutable local state and performs no I/O. Its effect is through generated scoring code:

- Numeric feature values are stored in the generated `Example` object as order-encoded integers for fast threshold comparison.
- Enum feature values are stored as bit masks.
- Traversal state is the current tree label in the generated function.
- The only score state is the aggregate `float Score` in generated `Evaluate()`, which adds the returned `boost` value from each tree.

Model behavior is sensitive to every threshold and leaf score. For example, this chunk contains repeated thresholds around `FractionNameInContext` values near `0.03`, `0.09`, `0.118`, `0.2182539701461792`, and higher splits such as `0.5634920597076416`; reference-count thresholds range from tiny cutoffs like `0.5`, `9.0`, and `15.5` to very large popularity cutoffs such as `24921.5`. The visible maximum threshold is `2147483648.0`, used as a sentinel-like file-proximity split.

## Dependencies

- `CompletionModelCodegen.py` defines the lowering contract for `boost`, `if_greater`, and `if_member`, including float order encoding and enum bitset generation.
- `CompletionModel.cmake` wires `model/forest.json` and `model/features.json` into the model-generation build rule.
- `model/features.json` is the feature schema. This chunk depends on every referenced feature name remaining declared there with the correct `NUMBER` or `ENUM` kind.
- `Quality.h` supplies clangd feature enum types for `SymbolCategory` and `Scope`, via `clang::clangd::SymbolQualitySignals::SymbolCategory` and `clang::clangd::SymbolRelevanceSignals::AccessibleScope`.
- `clang/Sema/CodeCompleteConsumer.h` supplies `clang::CodeCompletionContext::Kind` values used by `ContextKind`.
- Downstream clangd completion ranking code depends on the generated `Evaluate()` function, not on this chunk as a standalone parseable JSON fragment.

## Risks And Invariants

- The chunk is not standalone JSON. Editing or validating only this range can produce misleading results because both the opening and closing structural context are outside the requested lines.
- Operation names, feature names, enum labels, and JSON field names are schema-level API. A typo such as `FractionNameInContext` or `CCC_SymbolOrNewName` would either break generation or silently alter generated enum membership tests.
- `if_greater` uses `>=` in the code generator. Changing a threshold, or assuming strict greater-than from the operation name, changes boundary behavior.
- Floating-point thresholds are emitted through order encoding. Numeric fidelity matters; shortening values can move candidates across branch boundaries.
- Enum membership sets must stay within the enum cardinality assumptions used by the generator and must match the exact enum identifiers in the referenced C++ headers.
- Large negative leaves, especially the visible `-1.1897974014282227` and `-2.90056` range minimum, can dominate a tree's contribution. Local-looking score edits can have larger ranking impact than nearby small boosts.
- Top-level tree ordering is significant because generated function names and `Evaluate()` summation order are derived from array order. Moving an object changes generated symbol names and may affect floating-point accumulation order.
- Generated forest data should be treated as model artifact data. Manual edits risk divergence from the training/export pipeline and may be hard to reason about from one chunk alone.

## Unresolved Cross-Chunk References

- Lines before 335236 contain the start of tree 486 / generated `EvaluateTree485`, including the root split on `IsReservedName` and earlier branch predicates that select the first visible `else` arm.
- Lines after 339159 complete the active `Scope` membership set with values such as `FunctionScope` and `GlobalScope`, then provide the `then` and `else` boost leaves for that node.
- The tree that starts at line 338638 continues after this chunk to line 339936, so its full scoring behavior cannot be summarized from this slice alone.
- The outer JSON array boundaries, preceding trees, later trees, and the final closing bracket are outside this range.
- The feature value computation pipeline that populates `IsNameInContext`, `FractionNameInContext`, semantic proximity, scope distance, symbol category, and context kind is outside `forest.json`; this chunk only consumes those feature values.
- The generated C++ files are build outputs, not present in this slice. Any exact generated label names, function boundaries, and score summation context require running or reading the generator over the whole forest.
