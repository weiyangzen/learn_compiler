## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonFrameLowering.cpp`
- Purpose: main Hexagon frame-lowering implementation for PEI-stage work: frame creation/destruction, callee-saved spill/restore, CFI emission, shrink-wrapping, stack-object addressing, spill macro expansion, and spill-slot optimization.
- Key ABI model: long file comment defines SP/FP/AP roles. The aligned pointer `AP` exists only for the hard case `var-sized allocas + extra alignment`; `PS_aligna`, `PS_fia`, and `PS_alloca` are the central pseudo-ops this file materializes.
- Important configuration: many hidden `cl::opt`s steer behavior, notably `disable-hexagon-dealloc-ret`, `enable-stackovf-sanitizer`, `hexagon-shrink-frame`, `hexagon-fp-elim`, spill-function thresholds, spill-slot optimization, and save/restore long-call selection.
- Main integration points:
  - `HexagonCallFrameInformation` pass injects CFI when `MF.needsFrameMoves()`.
  - `emitPrologue` centralizes both prologue and epilogue placement so shrink-wrapping can move them away from entry/returns.
  - `hasFPImpl` and `getFrameIndexReference` decide SP/FP/AP-based addressing and expose the target’s stack model to generic LLVM frame logic.
- Important symbols/algorithms:
  - `findShrunkPrologEpilog` uses dominator/post-dominator trees and rejects loops.
  - `insertPrologueInBlock`/`insertEpilogueInBlock` handle musl varargs, `allocframe`, stack realignment, tail-call-aware restore/dealloc cases, and optional stack overflow checks.
  - `assignCalleeSavedSpillSlots` canonicalizes CSR sets across sub/super-registers, honoring reserved regs and AP.
  - `expandSpillMacros` lowers pseudo stack ops for predicate/modifier/HVX registers; `optimizeSpillSlots` tries to replace stack traffic with a physical register over a live range.
- Dependencies: `HexagonInstrInfo`, `HexagonRegisterInfo`, `HexagonMachineFunctionInfo`, `HexagonBlockRanges`, `MachineDominatorTree`, `MachinePostDominatorTree`, `LivePhysRegs`, `RegScavenger`, and Hexagon-specific opcodes/register classes.
- Risks:
  - Many special paths depend on ABI/subtarget state (`musl`, PIC, long calls, varargs, noreturn-stack-elim); correctness is spread across several helpers.
  - Spill-slot optimization is deliberately conservative but still assumes simple base+imm stack accesses and non-atomic/non-volatile memops.
  - CFI/SP/FP/AP offset math is subtle, especially around functions without `allocframe` and around formal-argument offsets already biased by `HexagonISelLowering`.
- Study notes: trace `determineCalleeSaves -> assignCalleeSavedSpillSlots -> emitPrologue -> insertCSRSpillsInBlock/insertPrologueInBlock -> insertCFIInstructions`. For AP behavior, read `needsAligna`, `processFunctionBeforeFrameFinalized`, and `getFrameIndexReference` together.

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonFrameLowering.h`
- Purpose: declares the Hexagon-specific `TargetFrameLowering` contract and exposes the stack-frame policy used by the `.cpp`.
- Key public contract:
  - Overrides LLVM frame-lowering hooks such as `emitPrologue`, `determineCalleeSaves`, `getFrameIndexReference`, `assignCalleeSavedSpillSlots`, and call-frame pseudo elimination.
  - `emitEpilogue` is intentionally empty because epilogue insertion is folded into `emitPrologue`.
  - `hasReservedCallFrame` and `targetHandlesStackFrameRounding` both return `true`, matching the target’s “allocate once” stack strategy.
- Important configuration/data:
  - `FirstVarArgSavedReg` tracks the first incoming arg register that may need vararg save-area handling.
  - `getCalleeSavedSpillSlots` defines the fixed ABI offsets for `R16-R27` and `D8-D13`.
- Private helper surface mirrors the implementation structure: alloca expansion, CSR spill/restore insertion, CFI insertion, spill-macro lowering, spill-slot optimization, shrink-wrap selection, and spill/restore helper selection.
- Dependencies: `Hexagon.h`, `HexagonBlockRanges.h`, `HexagonMCTargetDesc.h`, LLVM `MachineFrameInfo`/`TargetFrameLowering`, and Hexagon register/instruction classes referenced in method signatures.
- Risks: the header exposes several target guarantees that generic LLVM code will trust; in particular, the “reserved call frame” and “centralized epilogue in prologue hook” behavior makes this target less conventional than many backends.
- Study notes: use this file as the index for the `.cpp`; the overridden virtuals show which behaviors are target-visible and which helpers are internal implementation details.

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonGenExtract.cpp`
- Purpose: IR-level `FunctionPass` that recognizes shift/and idioms and replaces them with Hexagon `extractu` intrinsics (`hexagon_S2_extractu` / `hexagon_S2_extractup`).
- Important symbols/configuration:
  - `ExtractCutoff` limits how many replacements occur.
  - `NoSR0` avoids generating extracts with source offset 0, because plain logical ops combine better later.
  - `convert` is the core pattern matcher; `visitBlock` walks blocks bottom-up in dominator-tree order.
- Recognized forms: combinations of `lshr`/`ashr`, `shl`, and optional `and` masks over 32- or 64-bit integers. The pass reconstructs width `W`, source offset `SR`, and optional left shift `SL`.
- Dependencies: LLVM IR `PatternMatch`, `IRBuilder`, `DominatorTreeWrapperPass`, and Hexagon intrinsics headers.
- Integration role: canonicalizes bitfield extraction before instruction selection so Hexagon-specific bitfield ops are visible to later lowering rather than relying on generic combine luck.
- Risks:
  - Arithmetic right-shift cases are guarded carefully; masks must eliminate sign-fill bits or conversion is rejected.
  - Only integer widths 32/64 are supported.
  - The pass rewrites uses but leaves old instruction deletion to normal dead-code cleanup.
- Study notes: focus on how `CM`, `M`, `U`, `T`, and `W` are derived; that is the exact legality test for replacing the original bit-manipulation tree.

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonGenInsert.cpp`
- Purpose: machine-level optimization pass that synthesizes Hexagon `insert` instructions from existing virtual-register bit compositions, using bit-level value tracking to find “source + inserted slice” decompositions.
- Main pipeline:
  - Remove trivially dead machine code while preserving lifetime markers.
  - Run `BitTracker`/`HexagonEvaluator` to derive register-cell bit provenance.
  - Build register orderings (`BaseOrd`, `CellOrd`), collect candidate insert forms (`IFMap`), compute potentially removable registers, prune candidates, select one candidate per vreg, then emit `S2_insert`/`S2_insertp`.
- Important symbols/configuration:
  - Cutoffs and caps: `insert-vreg-cutoff`, `insert-dist-cutoff`, `insert-max-orl`, `insert-max-ifmap`.
  - Heuristic toggles: `insert-all0`, `insert-has0`, `insert-const`, plus timing flags.
  - Core data types: `RegisterSet`, `RegisterOrdering`, `OrderedRegisterList`, `IFRecord`, `CellMapShadow`.
- Dependencies: `BitTracker`, `HexagonBitTracker`, `MachineDominatorTree`, `MachineRegisterInfo`, and Hexagon register classes/opcodes. The pass works entirely on virtual regs and bit provenance, not on source-level patterns.
- Integration role: late target-specific code-size/dataflow optimization that tries to replace multi-instruction constructions with a single insert while also enabling dead-code fallout.
- Risks:
  - Heuristic-heavy: pruning by use-distance, removable-set coverage, and use-count metrics can change profitability materially.
  - Memory growth is explicitly capped; large functions may stop candidate discovery early.
  - Only integer and double-register classes are considered valid insert domains.
  - Generated inserts may reference registers also being rewritten; correctness depends on the later mass RAUW path in `generateInserts`.
- Study notes: read `findRecordInsertForms`, `computeRemovableRegisters`, `pruneCandidates`, and `selectCandidates` as one algorithm. The pass is more about bit-equivalence and dead-register opportunity than about local instruction pattern matching.

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonGenMemAbsolute.cpp`
- Purpose: machine pass that folds `CONST32`/`A2_tfrsi` followed by indexed load/store with zero offset into Hexagon absolute-set memory ops.
- Core matching:
  - Base-defining instruction must define a register from an immediate or global.
  - The next use must be a supported indexed load/store using that register as base with offset `0`.
  - The transformed use must dominate all other uses of the base register, and there must be at least 3 uses total.
- Important symbols:
  - `isValidIndexedLoad` and `isValidIndexedStore` map `_io` opcodes to `_ap` absolute-set forms.
  - `HexagonNumLoadAbsConversions` / `HexagonNumStoreAbsConversions` track conversions.
- Dependencies: `HexagonInstrInfo`, `MachineRegisterInfo`, `MachineDominatorTree`, target mem-operand helper APIs (`getBaseAndOffsetPosition`, `getMemOperandWithOffset`).
- Integration role: converts a def-use pair into a more specialized addressing form after machine instruction creation, relying on dominance/use-count rather than IR semantics.
- Risks:
  - Only immediate/global absolute bases are handled.
  - Rejects scalable offsets and nonzero indexed offsets.
  - Store case explicitly avoids `base == source` because the transformed instruction would mix def/use on one register.
  - The “more than 2 uses” profitability rule is simple and may miss profitable small cases.
- Study notes: this is a very local transform; inspect the def/use dominance test and the `RegPos` handling to see the exact load-vs-store operand conventions.

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonGenMux.cpp`
- Purpose: post-RA machine pass that reconstructs a single `mux` from paired conditional transfers when predication failed to subsume them and `.new` predicate proximity is no longer good enough.
- Important configuration: `hexagon-gen-mux-threshold` (`MinPredDist`) controls how far the predicate definition must be from the farther conditional transfer before mux generation is preferred.
- Core algorithm:
  - Work block-local only and require no virtual regs.
  - Track matching true/false conditional transfers to the same destination and predicate.
  - Reject cases where defs/uses between the two transfers would block moving them “up” or “down”.
  - Prefer placing the mux at the later transfer.
- Important symbols:
  - `CondsetInfo` records predicate and true/false instruction indexes.
  - `MuxInfo` stores the chosen replacement site and source operands.
  - `getMuxOpcode` selects among `C2_mux`, `C2_muxir`, `C2_muxri`, `C2_muxii`.
- Dependencies: `HexagonInstrInfo`, `HexagonRegisterInfo`, `LiveRegUnits`, per-block def/use maps over physical regs.
- Integration role: cleanup pass after scheduling/register allocation, complementing earlier conditional-set expansion passes by re-collapsing patterns that stayed as plain conditional moves.
- Risks:
  - Operates within a single basic block only.
  - Kill-flag recomputation is intentionally approximate but safe.
  - Register-pair destinations are excluded.
  - Iterator validity is defended manually because one candidate’s deletion can affect another.
- Study notes: the pass is easiest to read as “detect two half-definitions of one register, check movement legality, then replace with one mux and repair kills.”

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonGenPredicate.cpp`
- Purpose: machine pass that converts GPR-based boolean logic/comparisons into predicate-register forms when values originated from predicate copies.
- Main state:
  - `PredGPRs`: GPR virtual regs known to carry predicate values.
  - `PUsers`: instructions using those GPRs that may be rewritten.
  - `G2P`: cache mapping GPR carriers back to predicate regs.
- Important symbols/logic:
  - `collectPredicateGPR` seeds the analysis from `C2_tfrpr` and predicate `COPY`.
  - `getPredForm` maps scalar logical opcodes to predicate equivalents; compare-against-zero gets special handling via `C2_not`/`COPY`.
  - `convertToPredForm` builds a predicate-result instruction, then copies result back into a GPR and RAUWs the old def.
  - `isScalarPred` recursively proves a predicate value is scalar-safe before converting zero-comparisons.
- Dependencies: `HexagonInstrInfo`, `HexagonSubtarget`, `MachineRegisterInfo`, `MachineDominatorTree` pass registration, though the visible implementation does not consult the dominator tree directly.
- Integration role: removes unnecessary predicate<->GPR shuttling and exposes Hexagon predicate ops to later machine optimization/codegen.
- Risks:
  - Conversion only proceeds when every relevant use operand is already recognized as a predicate-carrying GPR.
  - Non-`isub_lo` subregister uses are rejected.
  - `getPredRegFor` may insert extra predicate copies when a producer is convertible but not yet rewritten, so pass ordering matters.
- Study notes: follow `collectPredicateGPR -> processPredicateGPR -> convertToPredForm -> eliminatePredCopies`. The pass is iterative because one conversion can create new predicate-carrying GPRs worth revisiting.

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonGlobalRegion.cpp`
- Purpose: partial infrastructure for Hexagon global scheduling regions, mainly per-block liveness bookkeeping for regions of machine basic blocks.
- `LivenessInfo`:
  - Constructor initializes `LiveIns` from block live-ins and `LiveOuts` from successor live-ins.
  - `parseOperands` computes per-instruction/bundle def/use/kill, treating predicated defs conservatively via `isPredicatedDef`.
  - `UpdateLiveness` recomputes live-ins by scanning a block backward from successor-driven live-outs.
- `BasicBlockRegion`:
  - Holds an ordered list of region blocks plus a `LivenessInfo` object per block.
  - `addBBtoRegion` appends blocks and seeds new liveness state.
- Dependencies: `HexagonGlobalRegion.h`, `HexagonTargetMachine.h`, `HexagonInstrInfo`, LLVM machine CFG APIs, `BitVector`, and debug support.
- Integration role: support code for global/VLIW scheduling experiments rather than a full scheduler itself; the file comment explicitly describes it as incomplete infrastructure.
- Risks:
  - Assumes acyclic regions with side exits and no side entrances.
  - Live-outs are approximated only from successor live-ins.
  - `UpdateLiveness` updates block live-ins but does not show broader fixed-point propagation across the whole region.
  - TODO notes acknowledge missing alias filtering and incomplete predicate handling.
- Study notes: this file is best read as scaffolding. The meaningful logic is in `parseOperands` and `UpdateLiveness`; region formation and scheduling policy are not implemented here.

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonGlobalRegion.h`
- Purpose: declarations for the lightweight region/liveness infrastructure used by Hexagon global scheduling code.
- Important symbols:
  - `LivenessInfo` encapsulates per-block `LiveIns`/`LiveOuts` plus operand parsing and incremental liveness update helpers.
  - `BasicBlockRegion` models a sequence of `MachineBasicBlock*` with stable ordering, per-block `LivenessInfo`, and lookup/removal helpers.
- Dependencies: LLVM `BitVector`, `DenseMap`, `TargetInstrInfo`, `TargetRegisterInfo`, `TargetMachine`, plus STL containers and smart pointers.
- Integration role: gives higher-level region code a place to attach block ordering and liveness state without modifying `MachineBasicBlock` directly.
- Risks:
  - Interface exposes mutation helpers (`addBBtoRegion`, `RemoveBBFromRegion`) but no explicit consistency pass beyond local index updates.
  - `findMBB`/`findNextMBB` are region-membership/order utilities only; there is no CFG validation in the interface.
- Study notes: pair this header with the `.cpp` to see which parts are real dataflow logic versus simple region container mechanics.
