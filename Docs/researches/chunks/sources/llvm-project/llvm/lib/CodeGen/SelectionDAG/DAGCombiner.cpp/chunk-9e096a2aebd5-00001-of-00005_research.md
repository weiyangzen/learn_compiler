## `sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/DAGCombiner.cpp`

This chunk implements the front half of LLVM’s SelectionDAG combiner: a codegen optimization pass that rewrites `SDNode`s into fewer, simpler, or more target-friendly DAG nodes before and after legalization. It is explicitly not IR `instcombine`; it works on lowering artifacts such as chains, loads/stores, target legality, carry nodes, vector reductions, and addressing-mode-sensitive patterns.

Important symbols and configuration:

- `DAGCombiner`: central class owning the combine loop, worklist, pruning list, alias-analysis handle, legality phase flags, and target hooks.
- `Run(CombineLevel AtLevel)`: initializes legality state, fills the worklist, legalizes nodes if needed, calls `combine()`, replaces uses, and deletes dead nodes.
- `visit(SDNode *)`: opcode dispatcher for many `ISD::*` node kinds.
- `combine(SDNode *)`: tries generic combines, target-specific `TLI.PerformDAGCombine`, promotion combines, and commuted CSE.
- Worklist helpers: `AddToWorklist`, `removeFromWorklist`, `getNextWorklistEntry`, `deleteAndRecombine`, `recursivelyDeleteUnusedNodes`.
- Replacement helpers: `CombineTo`, `CommitTargetLoweringOpt`, `ReplaceLoadWithPromotedLoad`.
- Hidden command-line controls include alias analysis, TBAA, load slicing stress, store merging, token-factor inline limits, load/op/store narrowing, topological sorting, and full combiner disablement.
- Statistics track nodes combined, indexed-load/store creation, load/store narrowing, sliced loads, FP-load/store-to-int transforms, and FP logic conversions.

Dependencies are deep in LLVM CodeGen and Analysis: `SelectionDAG`, `SelectionDAGNodes`, `TargetLowering`, `SelectionDAGTargetInfo`, `MachineFunction`, `MachineMemOperand`, `AliasAnalysis`, `BatchAAResults`, `KnownBits`, `SDPatternMatch`, and target/library/query APIs. The chunk also includes local headers `MatchContext.h` and `SDNodeDbgValue.h`, with visible template use of `EmptyMatchContext` and `VPMatchContext`.

The integration role is central to SelectionDAG lowering. The combiner runs at multiple `CombineLevel`s and changes behavior based on `LegalTypes`, `LegalOperations`, and `LegalDAG`. It coordinates generic canonicalization with target hooks through `TargetLowering::DAGCombinerInfo`, allowing targets to add worklist entries, replace nodes, delete unused nodes, and commit target-lowering optimizations.

Visible combine families include:

- Chain simplification: `visitTokenFactor`, chain operand pruning, token-factor flattening under `TokenFactorInlineLimit`.
- Multi-result cleanup: `visitMERGE_VALUES`, `SimplifyNodeWithTwoResults`, `*_LOHI`, `*ADDO*`, `*SUBO*`.
- Integer arithmetic: add/sub reassociation, average idiom formation, saturating add/sub, carry/borrow diamond reconstruction, division/remainder strength reduction, multiply-by-constant decomposition.
- Pointer arithmetic: `visitPTRADD` preserves/creates addressing-mode opportunities and respects target permission for potentially out-of-bounds pointer-arithmetic transforms.
- Vector handling: vector binop simplification, step/vector-scale folding, vector reductions reassociation, build-vector constant recognition.
- Logic/setcc folding: setcc equivalence helpers, folding logic of comparisons, bitwise-op hoisting through casts/shifts/shuffles.
- Demand-driven simplification: `SimplifyDemandedBits` and `SimplifyDemandedVectorElts` delegate to `TargetLowering`.

Key risks and invariants:

- Worklist correctness is delicate: deleted nodes are represented as null entries, `CombinerWorklistIndex` uses sentinel values, and listeners remove/track nodes during mutation.
- Combines must preserve legality by phase. Many transforms are guarded by `LegalOperations`, `LegalTypes`, `hasOperation`, and target-specific legality checks.
- Addressing-mode combines are conservative. `reassociationCanBreakAddressingModePattern` prevents reassociation from undoing useful CodeGenPrepare splits or target-legal memory offsets.
- Poison/undef/freeze semantics matter. Several transforms explicitly freeze operands, avoid opaque constants, preserve/dismiss flags, or handle exact division carefully.
- Multi-result nodes require `CombineTo` discipline so result counts/types match and dead values are handled safely.
- Compile-time controls are present: token-factor inlining and store-merge dependence limits prevent pathological quadratic/exponential behavior.

Study notes:

- Start with `Run()`, `combine()`, and `visit()` to understand the lifecycle.
- Then study `CombineTo()` and `recursivelyDeleteUnusedNodes()` because most correctness depends on replacement/deletion mechanics.
- Arithmetic visitors are pattern-heavy; read them with `SDPatternMatch` helpers in mind.
- Target interaction is pervasive: most profitable/legal decisions are delegated to `TargetLowering`.
- This chunk ends mid-file during FP min/max helper code, so later floating-point, memory, vector, and load/store implementations are not visible here.
