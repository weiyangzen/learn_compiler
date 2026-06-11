## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonConstExtenders.cpp`
Purpose: a `MachineFunctionPass` (`hexagon-cext-opt`) that hoists repeated Hexagon constant extenders into synthesized register initializers, then rewrites multiple extended uses to share that register. It targets code-size / instruction-count reduction for repeated large immediates and absolute/offset addressing forms.

Important symbols/configuration:
- `CountThreshold` / `ReplaceLimit`: hidden CLI knobs controlling minimum sharing opportunity and replacement cap.
- `OffsetRange`: normalized range model for admissible value deviations, including alignment/offset class; central to deciding whether one initializer can serve many uses.
- `RangeTree`: AVL-like interval tree over `OffsetRange` candidates, used to greedily choose common initializer points.
- `ExtRoot` vs `ExtValue`: splits “root” identity of an extended operand (symbol/global/CPI/etc.) from its concrete offset; immediates intentionally use root `0` and carry true value in `Offset`.
- `ExtExpr` / `ExtDesc`: capture how the extended value participates in an expression, including address forms like `##V + Rs<<S`, optional defined register `Rd`, and whether downstream uses can absorb constant deltas.
- Replacement helpers: `getRegOffOpcode`, `getDirectRegReplacement`, `replaceInstrExact`, `replaceInstrExpr`, `insertInitializer`.

Dependencies/integration:
- Tied tightly to Hexagon backend metadata in `HexagonInstrInfo`, `HexagonRegisterInfo`, `HexagonSubtarget`.
- Requires/preserves `MachineDominatorTreeWrapperPass`; uses `MachineRegisterInfo` for SSA-use walking and vreg creation.
- Rewrites machine instructions with `BuildMI`, including memory-mode changes (`io/ur` to `rr`) and COPY/REG_SEQUENCE substitutions.

Integration role:
- Runs after machine instructions exist and before final emission, optimizing constant-extended patterns across blocks.
- Handles both dataflow-like defs (`A2_tfrsi`, `combine*`, some abs-set forms) and direct uses in loads/stores/arithmetic.
- Special-cases stack slots and frame indices so frame-index-based addressing remains representable.

Risks:
- `RangeTree::update` never reinitializes `MaxEnd` to `Range.Max` before folding child maxima; after deletions/rotations this can leave stale large endpoints and over-report interval coverage.
- Greedy assignment/placement uses a single dominating definition point per initializer set; profitable but not globally optimal for distant uses.
- The pass skips personality functions entirely, so EH-heavy code misses the optimization.
- Rewrites absolute-set defs by retargeting all uses; correctness depends on every adjusted use having the expected immediate layout.

Study notes:
- The key mental model is “replace many `##root+offset` uses with one computed register plus per-use delta.”
- Read in order: `recordExtender` → `assignInits` → `calculatePlacement` → `insertInitializer` → `replaceInstr`.
- Debug printers are extensive and useful for understanding chosen initializers and range grouping.

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonConstPropagation.cpp`
Purpose: Hexagon machine-level constant propagation using a Wegman-Zadeck-style sparse executable-edge/dataflow algorithm, followed by CFG and instruction rewriting.

Important symbols/configuration:
- `ConstantProperties`: compact property lattice for zero/nonzero, finite/infinity/NaN, and sign classes.
- `LatticeCell`: value lattice element with `Top`, `Bottom`, explicit constant sets (up to `MaxCellSize = 4`), or property-only mode when exact-value tracking overflows.
- `MachineConstPropagator`: drives edge executability (`EdgeExec`), executable instructions (`InstrExec`), per-vreg cells, PHI handling, branch evaluation, CFG pruning, and rewrite ordering.
- `MachineConstEvaluator`: target-independent evaluator helpers for comparisons, bitwise ops, extensions, extracts, splats, and subregister evaluation.
- `HexagonConstEvaluator`: Hexagon-specific instruction evaluator/rewriter covering `tfr*`, `CONST32/64`, predicate constants, compares, muxes, ext ops, some vector ops, and branch simplification.

Dependencies/integration:
- Depends on machine SSA-ish properties in `MachineRegisterInfo`; uses `MachineBasicBlock`, `MachineInstrBuilder`, `TargetRegisterInfo`, and Hexagon instruction/register metadata.
- Rewriter mutates branches, removes dead edges/PHI inputs, inserts constant defs, and replaces some ops with simpler forms or `A2_nop`.
- Works entirely at machine level, after instruction selection, using actual Hexagon opcodes and register classes.

Integration role:
- Provides both classic constant folding and executable-path pruning.
- Rewrites branches when predicates become known, removes non-executable branch instructions, and updates CFG successor/predecessor/PHI structure.
- Replaces virtual-register defs with explicit constant materializations (`A2_tfrsi`, `A2_tfrpi`, `A2_combineii`, `CONST64`, `PS_true/false`) and canonicalizes some uses (`M2_maci`, `A2_and`, `A2_or`).

Risks:
- `evaluateANDrr` and `evaluateORrr` both initialize `L1` and `L2` from `Inputs.get(R2.Reg)`; that duplicated lookup is suspicious and likely a typo, reducing correctness/precision when `R1 != R2`.
- Precision deliberately degrades once a cell exceeds 4 exact values; some folds become impossible after conversion to property mode.
- Rewriting depends on previously propagated cells for old vregs; this is why traversal is post-order/backward, and accidental deviation from that strategy would be fragile.
- Branch evaluation intentionally bails on many unrecognized forms, so optimization coverage is selective.

Study notes:
- Read as two layers: generic sparse propagation framework, then Hexagon evaluator/rewrite hooks.
- The most important flow is `propagate()` (discover executable code and meet cells) followed by `rewrite()` (materialize constants and prune CFG).
- Property-based reasoning is especially important for predicate and compare folding even when exact values are not unique.

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonCopyHoisting.cpp`
Purpose: hoists identical `COPY` instructions from all successors of a predecessor block into the predecessor itself, reducing duplication.

Important symbols/configuration:
- Hidden CLI filter `cphoistfn` restricts the pass to one function by name.
- `CopyMIList`: per-basic-block `DenseMap<(SrcReg,DstReg), MachineInstr*>` for discovered copy instructions.
- Core methods:
  - `collectCopyInst` / `addMItoCopyList`: gather candidate copies.
  - `analyzeCopy`: checks whether a predecessor’s successors all start with the same hoistable copy.
  - `isSafetoMove`: verifies the copy’s dest has no prior def/use in the successor and source has no prior def.
  - `moveCopyInstr`: splices one copy to predecessor end and erases duplicates in sibling successors.

Dependencies/integration:
- Requires and preserves `SlotIndexesWrapperPass`, `LiveIntervalsWrapperPass`, and `MachineDominatorTreeWrapperPass`.
- Reanalyzes `SlotIndexes` and `LiveIntervals` after changes.
- Uses only virtual `IntRegs` copies; physical registers and non-int classes are ignored.

Integration role:
- This is a late machine CFG cleanup pass for Hexagon-specific copy traffic, likely especially useful after PHI lowering or predecessor/successor copy insertion.
- It only considers blocks with `succ_size() >= 2` and successors that each have a single predecessor; it refuses EH pads and address-taken blocks.

Risks:
- In `runOnMachineFunction`, the outer loop only inspects blocks with `pred_size() == 1`, then calls `analyzeCopy` on that sole predecessor. That means a predecessor is analyzed only if one of its successors has single-predecessor form; profitable cases may be skipped.
- `moveCopyInstr` erases copies from `drop_begin(DestBB->successors())`, assuming the moved `MI` came from the first successor encountered by `analyzeCopy`; that coupling is implicit.
- Safety checks are local to instructions before the copy inside each successor; no broader profitability/cycle model is used.

Study notes:
- This pass is structurally simple: collect local copies, then detect “same copy in every successor” diamonds/fanouts.
- Because it updates liveness after mutation, it is intended to preserve downstream register allocation/scheduling invariants rather than reasoning about them manually.

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonCopyToCombine.cpp`
Purpose: merges adjacent or movable 32-bit transfer/immediate-transfer instructions into wider Hexagon combine operations, and sometimes into `CONST64`, to reduce code size and exploit double-register forms.

Important symbols/configuration:
- Hidden flags:
  - `disable-merge-into-combines`
  - `disable-const64`
  - `max-num-inst-between-tfr-and-nv-store`
- `MachineFunctionProperties().setNoVRegs()`: pass requires physical-register code.
- Candidate classification:
  - `isCombinableInstType` recognizes `A2_tfr`, `A2_tfrsi`, and `V6_vassign`.
  - `areCombinableOperations` checks encoding feasibility, including mixed immediate/register combinations and `CONST64` legality.
- Motion/safety:
  - `findPotentialNewifiableTFRs` protects transfers feeding potentially newifiable stores.
  - `isSafeToMoveTogether` performs hazard checks, kill-flag adjustments, debug-instruction handling, and chooses insertion side.
- Emission helpers: `emitCombineRR/RI/IR/II`, `emitConst64`.

Dependencies/integration:
- Uses `HexagonInstrInfo`, `HexagonSubtarget`, `TargetRegisterInfo`, physical subregister/superregister relations, and Hexagon opcode families (`A2_combinew`, `A4_combine*`, `CONST64`, `V6_vcombine`).
- Sensitive to subtarget features such as HVX (`useHVXOps`) and tiny-core resource constraints (`CONST64` disabled there unless size opts force it).

Integration role:
- Runs as a machine peephole/packing pass after virtual registers are gone.
- Transforms pairs of neighboring 32-bit defs into 64-bit or wider vector defs when destination registers are adjacent and even-aligned.
- Also preserves store-newification opportunities by avoiding combines that would turn a newifiable single-word transfer into a double-register def.

Risks:
- Safety logic is intentionally conservative around side effects, kills, aliases, and debug instructions; missed combines are likely by design.
- The global flag `IsConst64Disabled` is mutated inside `runOnMachineFunction`; as a command-line option object, that statefulness can affect later functions in the same process.
- Pair search stops once it sees an unsafe candidate or redefinition of `I1`’s dest, so later valid pairings in the block are ignored.

Study notes:
- The crucial constraint is not just opcode compatibility but physical-register adjacency and whether one instruction can be legally moved next to the other.
- Read the pass in this order: `findPotentialNewifiableTFRs` → `findPairable` → `isSafeToMoveTogether` → `combine` → emission helpers.
- Immediate-combine encoding asymmetry matters: high and low halves have different immediate-width affordances.

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonDepArch.h`
Purpose: small architecture-version mapping header for Hexagon CPUs.

Important symbols/configuration:
- `Hexagon::ArchEnum`: enumerates supported architectural generations from `V5` through `V81`, plus `NoArch` and `Generic`.
- `getCpu(StringRef CPU) -> std::optional<ArchEnum>`: canonical string-to-arch mapper using `StringSwitch`.

Dependencies/integration:
- Depends only on `StringSwitch`, `StringRef`, and `std::optional`.
- Likely consumed by subtarget parsing and feature selection code elsewhere in the Hexagon backend.

Integration role:
- Centralizes CPU-name normalization, including aliases like `generic -> V5`, `hexagonv67t -> V67`, `hexagonv71t -> V71`.
- Returning `std::nullopt` on unknown strings forces callers to handle unsupported CPUs explicitly.

Risks:
- `ArchEnum::Generic` exists but `getCpu("generic")` returns `V5`, not `Generic`; that is probably intentional but worth remembering.
- CPU alias coverage is explicit and closed; newly added architecture strings must be kept in sync manually.

Study notes:
- This file is a thin policy boundary between frontend CPU strings and backend architectural enums.
- The meaningful detail is the alias table, not the enum itself.

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonDepArch.td`
Purpose: generated TableGen feature declarations that expose Hexagon architecture-version predicates to instruction definitions and assembler matching.

Important symbols/configuration:
- For each architecture version (`V5`…`V81`):
  - `ArchV* : SubtargetFeature<...>` sets `HexagonArchVersion`.
  - `HasV* : Predicate<"HST->hasV*Ops()">, AssemblerPredicate<(all_of ArchV*)>` binds C++ subtarget predicates and assembler gating.

Dependencies/integration:
- Consumed by TableGen-generated instruction/predicate machinery.
- Relies on `HexagonSubtarget` exposing matching `hasV*Ops()` methods and a `HexagonArchVersion` field of `Hexagon::ArchEnum`.

Integration role:
- This is the declarative bridge between architecture version selection and per-instruction availability in both compiler and assembler.
- Because it is auto-generated, it should track the authoritative architecture list rather than be hand-edited.

Risks:
- Sync risk with `HexagonDepArch.h` and subtarget methods: new architectures require coordinated updates across enum mapping, generated predicates, and subtarget implementation.
- Generated nature means local edits would be lost.

Study notes:
- Useful mainly for understanding how versioned instruction predicates are exposed in TableGen.
- The pattern is uniform; one example is enough to infer the rest.

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonDepDecoders.inc`
Purpose: generated immediate-decoder helpers for Hexagon disassembly.

Important symbols/configuration:
- Small static functions like `s6_0ImmDecoder`, `s31_1ImmDecoder`, `s30_2ImmDecoder`, etc.
- Each helper delegates to `signedDecoder<N>(MI, tmp, Decoder)` with a specific bit width and returns `MCDisassembler::Success`.
- Clang-only pragmas suppress `-Wunused-function` on generated helpers.

Dependencies/integration:
- Intended for inclusion into Hexagon MC disassembler sources.
- Depends on `MCInst`, `MCDisassembler`, and a `signedDecoder<N>` helper defined elsewhere in the including translation unit.

Integration role:
- Encodes declarative immediate-field semantics as concrete decoder entry points referenced by generated decode tables.
- The function names capture field width and left-shift/position conventions from the generator.

Risks:
- All helpers unconditionally return `Success`; any validation responsibility must live inside `signedDecoder` or the caller.
- Generated files like this are easy to misuse if the including TU does not provide the expected decoder templates/utilities.

Study notes:
- Treat this as generated ABI/tooling glue, not hand-maintained logic.
- The only real semantic content is the mapping from helper name to signed bit width passed into `signedDecoder`.
