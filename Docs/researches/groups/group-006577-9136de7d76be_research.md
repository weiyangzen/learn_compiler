## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVTargetTransformInfo.cpp`
Purpose: main RISC-V `TargetTransformInfo` implementation for LLVM IR-level cost modeling and vectorization heuristics. It answers optimizer queries for immediates, vector shuffles, masked memory ops, reductions, casts, arithmetic, loop unrolling, addressing, memcmp expansion, outlining, and some InstCombine hooks.

Important symbols/configuration:
- Hidden CLI knobs: `riscv-v-register-bit-width-lmul`, `riscv-v-slp-max-vf`, `riscv-v-min-trip-count`, `enable-riscv-or-like-select`.
- Core helpers: `getRISCVInstructionCost`, `getEstimatedVLFor`, `getStaticDataAddrGenerationCost`, `getConstantPoolLoadCost`, `getSlideCost`.
- Immediate folding heuristics: `canUseShiftPair`, `canUseShiftCmp`, `getIntImmCostImpl`.
- Shuffle modeling paths: direct RVV op costing, `costShuffleViaSplitting`, `costShuffleViaVRegSplitting`, fixed-length special cases, scalable-vector fallback.
- Large intrinsic and reduction cost tables/handlers: `VectorIntrinsicCostTable`, `getIntrinsicInstrCost`, `getArithmeticReductionCost`, `getMinMaxReductionCost`, `getExtendedReductionCost`.
- MI/IR optimization hooks: `isProfitableToSinkOperands`, `shouldTreatInstructionLikeSelect`, `instCombineIntrinsic`.

Dependencies:
- Uses `RISCVSubtarget`/`RISCVTargetLowering` heavily for extension checks (`Zbb`, `Zbs`, `Zvbb`, `V`, `P`, `bf16/f16`, segment-load features, fusion flags, fixed-length-via-RVV policy).
- Relies on LLVM generic TTI infrastructure (`BasicTTIImplBase`, `TargetTransformInfo`) and RVV lowering helpers (`RISCVMatInt`, `processShuffleMasks`, legalization queries).
- Many cost paths are tied to `MVT` legalization and `LMUL` scaling.

Integration role:
- Feeds LoopVectorize, SLP, InstCombine, mem intrinsic lowering, unrolling, LSR, reduction expansion, and code size/throughput modeling for the RISC-V backend.
- Encodes many backend-specific legal/illegal cases so mid-end transforms avoid generating RVV patterns the backend cannot lower profitably.

Risks:
- Numerous conservative fallbacks to `BaseT` or `getInvalid`; profitability can shift sharply with legalization details.
- Repeated “P extension fixed vectors” escape hatch returns constant cost `1`, explicitly avoiding crashes but weakening model quality.
- Some comments mark approximation gaps: scalable shuffle modeling, memory-op over/undercosting, `VL` estimates, ordered reduction handling, and split-vector special cases.
- Behavior depends on subtarget feature combinations; uncommon extension mixes may be lightly modeled.

Study notes:
- Read in clusters: immediates/materialization, shuffle costs, masked/strided/interleaved memory, reductions, casts/arithmetic, then loop/unrolling hooks.
- Watch the distinction between fixed vectors lowered through RVV vs native scalable vectors.
- Many “free” costs mean “avoid hoisting/materializing” rather than “zero machine instructions.”

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVTargetTransformInfo.h`
Purpose: declaration surface for `RISCVTTIImpl`, the RISC-V-specific `BasicTTIImplBase` specialization.

Important symbols/configuration:
- State: `const RISCVSubtarget *ST`, `const RISCVTargetLowering *TLI`.
- Private helpers declared here mirror the `.cpp` organization: estimated VL, RVV opcode costing, constant-pool load cost, static address generation, slide shuffle cost.
- Public overrides cover essentially all major TTI hooks: vectorization support, memory op legality/cost, shuffle/scalarization/cast/arithmetic/reduction cost, register classes, addressing mode preference, memcmp expansion, operand sinking, select-like treatment, outlining attribute filtering, intrinsic combining.
- Inline legality policies:
  - `supportsScalableVectors` requires `V` plus minimum VLEN at least one RVV block.
  - `preferTailFoldingOverEpilogue` / `getPreferredTailFoldingStyle` prefer EVL-based tail folding when RVV exists.
  - `preferEpilogueVectorization` is explicitly disabled.
  - `isLegalMaskedLoadStore` / `isLegalMaskedGatherScatter` gate on RVV, alignment, fixed-length-via-RVV policy, and legal element types.
  - `forceScalarizeMaskedGather/Scatter` on RV64 without EEW=64 vector index support.
  - `getVPLegalizationStrategy` whitelists supported VP intrinsics.

Dependencies:
- Couples LLVM TTI API to `RISCVSubtarget`, `RISCVTargetLowering`, `RISCVVType`, and RISC-V opcode/feature predicates.
- Includes inline backend policy, not just declarations, so changes here directly affect optimizer legality queries.

Integration role:
- Defines the contract the rest of LLVM uses to ask “can/should I do this on RISC-V?”
- Header-level inline methods encode fast legality answers used broadly without going through the `.cpp`.

Risks:
- Header embeds policy decisions that must stay consistent with lowering and legalization; mismatch can cause invalid transforms or missed optimization.
- VP support is explicit allowlist-based, so new VP intrinsics require deliberate maintenance.
- Register-count/class answers are simplified abstractions and may hide calling-convention or mask-register subtleties.

Study notes:
- Treat this file as the capability map; the `.cpp` supplies the quantitative model.
- The most consequential inline pieces are scalable-vector enablement, masked memory legality, VP legalization, and reduction/vectorization legality.

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVVLOptimizer.cpp`
Purpose: MachineFunction pass that reduces per-instruction RVV `VL` operands before `vsetvli` insertion, using sparse backward dataflow over demanded vector length.

Important symbols/configuration:
- Pass name/debug: `riscv-vl-optimizer`.
- `DemandedVL`: wrapper around `MachineOperand` with lattice-like `max()` and `vlmax()` sentinel handling.
- `OperandInfo`: models operand `EMUL` and `EEW`; compatibility check ensures producer/user lane-layout agreement.
- Main pass state: `DemandedVLs`, `Worklist`, `MRI`, `MDT`, `TII`.
- Core methods:
  - `isSupportedInstr`: excludes ops whose semantics depend on lanes past VL, stores, unsupported pseudos, some scalar-insert forms.
  - `isCandidate`: ensures a safe single-def, no live implicit defs, no FP exceptions, no volatile MMOs.
  - `checkUsers`: recursively peeks through `COPY`, PHI, tuple `INSERT_SUBREG`, verifying compatible EEW/EMUL all the way to real users.
  - `getMinimumVLForUser`: computes tighter demanded VL from a use, including special-case `vslidedown.vx` patterns from extractelement lowering.
  - `transfer`: propagates demanded VL backward to vector-producing defs.
  - `tryReduceVL`: rewrites instruction VL operand if a dominating smaller/common VL is available, optionally moving the MI to satisfy dominance.

Dependencies:
- Deeply tied to RVV pseudo metadata: `RISCVVPseudosTable`, `RISCVII` TSFlags helpers, `RISCVInstrInfo`, `RISCVRegisterInfo`.
- Requires `MachineDominatorTree`; assumes RVV pseudos still carry SEW/VL operands.
- Uses detailed opcode tables to derive operand EEW semantics.

Integration role:
- Runs in the MI pipeline before `RISCVInsertVSETVLI`.
- Shrinking VL can reduce later `vsetvli` pressure and enable smaller active vector lengths without changing elementwise semantics.

Risks:
- Opcode/operand EEW table is extensive and manual; missing/new pseudos degrade optimization or force conservative bailouts.
- Dominance-sensitive rewrite logic is subtle; correctness depends on safe motion checks and special handling for fault-only-first loads.
- `checkUsers` intentionally aborts on cases it cannot model; coverage gaps directly limit optimization reach.
- Tuple/segmented-store handling is specialized and fragile if tuple lowering changes.

Study notes:
- The pass is fundamentally a backward demanded-lanes analysis over MI SSA, not a general value-range pass.
- Read `getOperandLog2EEW` first; most of the pass’s correctness hinges on that EEW/EMUL reasoning.

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVVMV0Elimination.cpp`
Purpose: SSA MachineFunction pass that removes remaining virtual `vmv0`-class mask operands by materializing copies to physical `$v0` before register allocation.

Important symbols/configuration:
- Pass name/debug: `riscv-vmv0-elimination`.
- `isVMV0`: tests `MCOperandInfo.RegClass == RISCV::VMV0RegClassID`.
- `runOnMachineFunction`:
  - skips when RVV disabled.
  - in `NDEBUG` builds, asserts no inserted `$v0` copy would clobber an earlier read or live-out use.
  - scans instructions for a single `vmv0` operand, peeks through one defining copy, inserts `COPY -> $v0`, rewrites operand to physical `V0`.
  - tracks dead copies into `vmv0` and erases them.
  - recomputes reg classes for leftover virtual `vmv0` uses; only inline asm is allowed to keep them.

Dependencies:
- Uses `MachineRegisterInfo`, `TargetInstrInfo`, `TargetRegisterInfo`, RISC-V regclass metadata, and subtarget `hasVInstructions`.
- Assumes mask operands in pseudos are represented via singleton `VMV0RegClass`.

Integration role:
- Sits between selection/optimization and register allocation.
- Prevents coalescing from creating illegal multi-use `vmv0` situations that the allocator cannot satisfy.

Risks:
- The pass intentionally hardwires physical `$v0`; scheduling freedom around mask uses is reduced.
- Assertions reveal strong CFG/live-range assumptions; if upstream changes allow `v0` clobber/live-through patterns here, this pass will need redesign.
- Only peeks through one copy, so more complex copy chains are left to generic machinery.

Study notes:
- This is a correctness/allocatability cleanup pass more than a profitability optimization.
- The key invariant is “non-inline-asm uses should not remain in `VMV0RegClass` after this pass.”

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVVSETVLIInfoAnalysis.cpp`
Purpose: implementation of the analysis helpers used to reason about current/required `VL`/`VTYPE` state for `RISCVInsertVSETVLI` and related passes.

Important symbols/configuration:
- Utility accessors: `getVLOp`, `getSEWOp`, `getVecPolicyOp`, `getTWidenOp`, `getVNInfoFromReg`.
- Semantic helpers:
  - `getEEWForLoadStore`, `isMaskRegOp`, `hasUndefinedPassthru`, `isLMUL1OrSmaller`.
  - `areCompatibleVTYPEs`: compares two encoded vtypes under a `DemandedFields` mask.
  - `getDemanded`: derives which VL/VTYPE subfields an instruction actually cares about.
- `RISCVVSETVLIInfoAnalysis` methods:
  - `forwardVSETVLIAVL`: canonicalizes AVL by forwarding through defining `vsetvli` when VLMAX matches.
  - `getInfoForVSETVLI`: extracts exact state transition from explicit vector-config instructions.
  - `computeInfoForInstr`: infers the required `VSETVLIInfo` for a normal RVV instruction, including policy, AVLs, VLMAX sentinel conversion, scalar insert/extract peculiarities, `TWiden`, alt format, and load/store EEW assertions.

Dependencies:
- Uses `LiveIntervals`/`VNInfo` to tie AVL register operands to specific reaching defs when available.
- Driven by `RISCVInstrInfo`/`RISCVII` TSFlags and `RISCVVType` encoding/decoding rules.
- Sensitive to subtarget features such as fixed VLEN knowledge and FP64 vector support.

Integration role:
- Supplies the semantic comparison layer that lets `RISCVInsertVSETVLI` reuse or merge vector configuration state safely.
- Encodes “what part of VL/VTYPE matters” rather than just “what operands were present.”

Risks:
- Semantics around tail/mask agnostic vs undefined passthru are subtle; comments explicitly distinguish architectural agnostic from compiler-undefined.
- Correctness depends on TSFlags and opcode classification staying aligned with lowering.
- Some choices are intentionally approximated for state tracking, e.g. scalar extracts with invented AVL.

Study notes:
- `getDemanded` is the conceptual center: it defines when two vector states are interchangeable for a given MI.
- The AVL-forwarding optimization is small but important for collapsing chains of dependent `vsetvli` results.

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVVSETVLIInfoAnalysis.h`
Purpose: declarations and core data structures for VSETVLI state analysis.

Important symbols/configuration:
- `DemandedFields`: lattice of which VL/VTYPE properties must be preserved.
  - VL: `VLAny`, `VLZeroness`.
  - VTYPE: graded `SEW`, graded `LMUL`, `SEWLMULRatio`, `TailPolicy`, `MaskPolicy`, `VILL`, `TWiden`, `AltFmt`.
  - helpers: `usedVTYPE`, `usedVL`, `demandVTYPE`, `demandVL`, `doUnion`, `all`.
- `VSETVLIInfo`: abstract state after a vector-config point.
  - AVL state variants: register-def (`VNInfo` + reg), immediate, VLMAX, unknown.
  - VTYPE fields: `VLMul`, `SEW`, `TailAgnostic`, `MaskAgnostic`, `SEWLMULRatioOnly`, `AltFmt`, `TWiden`.
  - major operations: `hasSameAVL`, `hasSameVLMAX`, `hasCompatibleVTYPE`, `isCompatible`, `intersect`, `encodeVTYPE`, `hasNonZeroAVL`.
- `RISCVVSETVLIInfoAnalysis`: lightweight analysis wrapper storing `RISCVSubtarget*` and optional `LiveIntervals*`.

Dependencies:
- Pulls in `RISCV.h`, `RISCVSubtarget.h`, and codegen liveness infrastructure.
- `VSETVLIInfo` deliberately depends on `LiveIntervals` when available for precision, but degrades without it.

Integration role:
- Provides the state lattice and comparison primitives for passes that propagate or coalesce `vsetvli` state.
- `intersect()` is the merge operator for predecessor states; `isCompatible()` is the reuse test for an existing state versus an instruction’s requirements.

Risks:
- Union-backed AVL storage plus manual state tracking is compact but easy to misuse if invariants slip.
- Equality/compatibility semantics differ intentionally (`hasSameAVL`, `hasSameAVLLatticeValue`, `hasEquallyZeroAVL`); callers must choose correctly.
- `SEWLMULRatioOnly` state is a specialized optimization mode and narrows which queries are valid.

Study notes:
- Read this header before the `.cpp`; it defines the lattice vocabulary the implementation manipulates.
- The distinction between “exact AVL equality”, “same lattice value”, and “same zero/nonzero behavior” is central to later VSETVLI reuse decisions.
