## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonTargetTransformInfo.h`
Defines `HexagonTTIImpl`, the Hexagon-specific `TargetTransformInfo` implementation layered on `BasicTTIImplBase`. Its role is to feed Hexagon-aware cost/legality/unrolling/vectorization answers into middle-end optimizations while delegating unspecified behavior to generic TTI.

Important symbols:
- `HexagonTTIImpl(const HexagonTargetMachine*, const Function&)`: binds per-function `HexagonSubtarget` and `HexagonTargetLowering`.
- Helpers `useHVX()`, `isHVXVectorType(Type*)`, `getTypeNumElements(Type*)` indicate the implementation is heavily HVX-aware.
- Scalar hooks: `getPopcntSupport`, `getUnrollingPreferences`, `getPeelingPreferences`, `getPreferredAddressingMode`, cache/prefetch queries.
- Vector hooks: register counts/widths, interleave factor, minimum VF, multiple cost-model entry points (`getMemoryOpCost`, `getShuffleCost`, `getArithmeticInstrCost`, `getCastInstrCost`, `getVectorInstrCost`, etc.), masked memory legality, reduction expansion, lookup table decision.

Configuration/policy visible in-header:
- `shouldMaximizeVectorBandwidth()` always `true`.
- `supportsEfficientVectorElementLoadStore()` and `prefersVectorizedAddressing()` always `false`.
- `enableInterleavedAccessVectorization()` always `true`.
- `hasBranchDivergence()` and `enableAggressiveInterleaving()` always `false`.
- `getPartialReductionCost` returns `InstructionCost::getInvalid()`, explicitly declining a model there.

Dependencies and integration:
- Tied to `HexagonSubtarget`, `HexagonTargetLowering`, `HexagonTargetMachine`, LLVM TTI interfaces, and IR `Function`.
- This header is the contract for the corresponding `.cpp`; it is central to loop/vectorizer/codegen-prep heuristics for Hexagon.

Risks/study notes:
- Many profitability/legality decisions hinge on out-of-line implementations not shown here; this header alone mainly exposes optimization surface area.
- Constant inlined answers can strongly bias vectorizer behavior; verify them against actual HVX/scalar hardware constraints when studying regressions.
- `getTypeNumElements` explicitly assumes scalar/vector-only callers; misuse on aggregates would be invalid by contract.

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonTfrCleanup.cpp`
Implements a post-register-allocation `MachineFunctionPass` that cleans up redundant or suboptimal transfer/copy instructions when the copied source is known to be an immediate in the same block.

Purpose and flow:
- Tracks per-basic-block known immediate values in integer registers via `ImmediateMap` (`DenseMap<unsigned, uint64_t>`).
- Rewrites register-register transfers (`A2_tfr`, `A2_tfrp`, `COPY`) into direct constant materialization when the source register’s value is known.
- Removes self-assignments and can replace undef self-copies with `IMPLICIT_DEF`.

Important symbols:
- `HexagonTfrCleanup : MachineFunctionPass`
- `isIntReg`, `setReg`, `getReg`: register classification and 32/64-bit immediate tracking.
- `updateImmMap`: updates or invalidates known immediates after each instruction; clears on calls/regmasks.
- `rewriteIfImm`: builds `A2_tfrsi`, `A2_tfrpi`, `A2_combineii`, or `CONST64` depending on width/value/subtarget.
- `eraseIfRedundant`: removes `Rd = Rd` and conditional transfer equivalents.
- `runOnMachineFunction`: per-block forward scan, optional `SlotIndexes` maintenance.

Dependencies/integration:
- Uses `HexagonInstrInfo`, `TargetRegisterInfo`, `SlotIndexes`, `MachineInstrBuilder`, and Hexagon register classes/subregisters.
- Runs after register allocation; comments explicitly describe emitted machine code patterns it fixes.

Subtarget-specific behavior:
- For 64-bit immediates on TinyCore, `CONST64` generation is disabled because it needs load resources.
- 64-bit register tracking is modeled through `isub_lo`/`isub_hi` subregisters.

Risks/study notes:
- Knowledge is block-local and aggressively cleared on calls/regmasks; profitable cross-block cases are intentionally ignored.
- `rewriteIfImm` assumes copy source/destination width match (`assert`), so incorrect register class formation earlier would trip here.
- The pass preserves slot indices when possible, then repairs changed blocks; index correctness is a key maintenance concern.
- Immediate tracking only recognizes `A2_tfrsi`/`A2_tfrpi` as constant defs; other constant-forming instruction patterns are invisible to this pass.

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonVExtract.cpp`
Implements a `MachineFunctionPass` that replaces repeated `V6_extractw` operations from the same vector register with one vector spill/store plus scalar loads from stack memory.

Purpose and algorithm:
- Collect all `V6_extractw` users grouped by source vector register.
- If occurrences for a vector exceed `VExtractThreshold` (hidden CLI opt, default `1`), materialize the vector to a fresh stack object once, then replace each extract with an address computation plus scalar load.
- This trades multiple extract instructions for one store and multiple loads.

Important symbols/configuration:
- `cl::opt<unsigned> VExtractThreshold("hexagon-vextract-threshold", ...)`
- `genElemLoad`: emits either constant-offset `L2_loadri_io` if extract index is recognized as a compile-time `A2_tfrsi`, or dynamic indexed load via `A2_andir` + `L4_loadri_rr`.
- `EmitAddr` lambda: forms stack addresses using `PS_fia` or `PS_fi`, depending on aligned base register availability.
- Stack alignment base register `AR` comes from `HexagonMachineFunctionInfo::getStackAlignBaseReg()`.

Dependencies/integration:
- Depends on `HexagonInstrInfo`, `HexagonRegisterInfo`, `HexagonMachineFunctionInfo`, `MachineFrameInfo`, and `MachineRegisterInfo`.
- Allocates non-spill stack objects deliberately to preserve alignment even with variable-sized stack objects.
- Updates alignment requirements by mutating the defining `PS_aligna` if an aligned base register exists.

Behavior details:
- Uses `HRI.getSpillAlign` / `getSpillSize` for vector-reg-class-specific stack layout.
- Chooses store opcode based on register class: `V6_vS32b_ai` for `HvxVRRegClassID`, otherwise `PS_vstorerw_ai`.
- Handles subregister extracts by offsetting base by half the vector size when needed.

Risks/study notes:
- Assumes `MRI.getVRegDef(VecR)` exists and is unique; unsuitable for physical regs or ambiguous defs.
- The constant-index fast path is intentionally narrow: only direct `A2_tfrsi` defs with no subreg on the index register.
- Replacing register extracts with memory traffic may hurt if extracts were cheap or if stack pressure/cache behavior is poor; the threshold governs this tradeoff.
- Alignment-update logic asserts the align base def is `PS_aligna`; broken frame setup would surface here.

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonVLIWPacketizer.cpp`
Large Hexagon VLIW packetization pass implementation. It packetizes post-RA machine instructions using DFA resource tracking plus extensive Hexagon-specific legality, hazard, and transformation logic.

Purpose and top-level flow:
- `HexagonPacketizer` is a `MachineFunctionPass` requiring no virtual registers.
- Removes `KILL` pseudos, optionally translates TinyCore duplex instructions, packetizes each scheduling region between boundaries, translates back if needed, and finally unpacketizes solo/debug/inline-asm instructions from bundles.
- Marks functions as `FailsVerification()` due to known verifier issues.

Important configuration flags:
- `DisablePacketizer`
- `Slot1Store`
- `PacketizeVolatiles`
- `EnableGenAllInsnClass`
- `DisableVecDblNVStores`
- external `ScheduleInlineAsm`

Core classes/symbols:
- `HexagonPacketizer`
- `HexagonPacketizerList : VLIWPacketizerList`
- `reserveResourcesForConstExt` / `tryAllocateResourcesForConstExt`: constant-extender resource management.
- Numerous legality helpers: `isCallDependent`, `cannotCoexist`, `hasDeadDependence`, `hasControlDependence`, `hasRegMaskDependence`, `hasDualStoreDependence`.
- Promotion helpers: `.new`, `.cur`, new-value store, allocframe/store glue, new-value jump glue, offset rewriting.

Integration and dependencies:
- Deeply tied to `HexagonInstrInfo`, `HexagonRegisterInfo`, `HexagonSubtarget`, DFA resource tracker, scheduling DAG `SUnit`, alias analysis, branch probabilities, dominators, loops, frame info, and packet/bundle manipulation utilities.
- Adds Hexagon-specific scheduling mutations: `UsrOverflowMutation`, `HVXMemLatencyMutation`, `BankConflictMutation`.

Key behaviors:
- Supports packet-time opcode rewrites: `.new`, `.cur`, duplex translation, offset rewriting, caller-SP/callee-SP store adjustment.
- Allows selective pruning of scheduler dependencies if Hexagon packet semantics make it safe.
- Handles special cases for calls, returns, loop setup packets, predicated complement instructions, volatile/order deps, post-increment/addressing-mode restrictions, inline asm, constant extenders, and stalls against the previous packet.
- `unpacketizeSoloInstrs` deliberately pulls `INLINE_ASM` and debug instructions back out of bundles after temporary packetization.

Risks/study notes:
- This file is policy-dense; many correctness constraints are encoded as ad hoc target rules rather than a single declarative model.
- Statefulness matters: flags such as `PromotedToDotNew`, `GlueAllocframeStore`, `GlueToNewValueJump`, `ChangedOffset`, `FoundSequentialDependence` must be reset and rolled back correctly.
- Several transformations temporarily mutate instructions/opcodes/offsets and then undo them if packetization fails; rollback bugs are a major risk area.
- The pass knowingly sets `FailsVerification`, so downstream debugging should account for verifier noncompliance here.
- Memory-order handling is permissive in places (`PacketizeVolatiles`, alias-based load/store reordering); this is a critical correctness/performance study area.

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonVLIWPacketizer.h`
Declares `HexagonPacketizerList`, Hexagon’s specialization of `VLIWPacketizerList`, and exposes the packetizer state and helper APIs used by the `.cpp`.

Purpose:
- Header for the Hexagon DFA packetizer implementation and its Hexagon-specific packet formation/pruning logic.

Important symbols/state:
- Packet history/state: `OldPacketMIs`, `PromotedToDotNew`, `GlueAllocframeStore`, `GlueToNewValueJump`, `ChangedOffset`, `Dependence`, `FoundSequentialDependence`, `MemShufDisabled`, `IgnoreDepMIs`, stall tracking, duplex tracking, slot0-only tracking.
- Analysis handles: `MBPI`, `MLI`.
- Core overrides: `initPacketizerState`, `ignorePseudoInstruction`, `isSoloInstruction`, `isLegalToPacketizeTogether`, `isLegalToPruneDependencies`, `addToPacket`, `endPacket`, `shouldAddToPacket`.
- Hexagon-only helpers for `.cur`/`.new` promotion, call dependence, offset rewriting, constant extenders, dead/control/regmask/dual-store dependence, and stall calculation.

Dependencies/integration:
- Includes only packetizer/scheduler-facing LLVM headers; forward-declares Hexagon target classes and pass dependencies.
- Serves as the public internal interface between the pass driver and packetizer logic.

Risks/study notes:
- The number of mutable booleans reflects how much transaction-like behavior packetization needs; reading `.cpp` with these fields in mind is essential.
- `isCurifiable` is declared but not defined in the visible subset; verify whether it is unused or defined elsewhere before assuming dead API.
- This header is a good map of packetizer concerns: legality, pruning, resource reservation, offset rewriting, and performance stall avoidance.

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonVectorCombine.cpp`
Implements `HexagonVectorCombine`, a function pass utility for HVX-oriented IR transformations. It has two major subcomponents: `AlignVectors` for alignment-driven load/store rewriting and `HvxIdioms` for recognizing/rewriting HVX-friendly idioms such as fixed-point multiplies, gather/scatter, and masked memory alignment updates.

Purpose and major structure:
- `HexagonVectorCombine::run()` gates all work on `HST.useHVXOps()` and hidden flags `VAEnabled` / `VIEnabled`.
- `AlignVectors` groups related memory ops by computable pointer deltas, coalesces/moves them, and synthesizes aligned loads/stores with `valign`/`vlalign`.
- `HvxIdioms` pattern-matches IR idioms and replaces them with Hexagon intrinsics/pseudos.

Important configuration:
- `DumpModule`, `VAEnabled`, `VIEnabled`, `VADoFullStores`
- `VAGroupCountLimit`, `VAGroupSizeLimit`, `MinLoadGroupSizeForAlignment`
- `DEFAULT_HVX_VTCM_PAGE_SIZE` hard-coded to `131072`

Key `HexagonVectorCombine` helpers:
- Type/value utilities: `getIntTy`, `getByteTy`, `getBoolTy`, `getConstInt`, `getIntValue`, `isZero`, `isUndef`, `isTrue`, `isFalse`, `getHvxTy`.
- Size/alignment/vector helpers: `getSizeOf`, `getTypeAlignment`, `length`, `splitVectorElements`, `joinVectorElements`.
- IR construction helpers: `insertb`, `vlalignb`, `vralignb`, `concat`, `vresize`, `rescale`, `vlsb`, `vbytes`, `subvector`, `sublo`, `subhi`, `vdeal`, `vshuff`, `createHvxIntrinsic`.
- Analysis helpers: `calculatePointerDifference`, `getNumSignificantBits`, `getKnownBits`, `isSafeToClone`, `isSafeToMoveBeforeInBB`.

`AlignVectors` specifics:
- Builds `AddrGroups` by traversing the dominator tree and using `calculatePointerDifference`.
- `AddrInfo` records instruction, address, value type, existing vs needed alignment, and offset within a group.
- `MoveGroup` represents a co-movable load/store cluster, including dependency clones for upward motion.
- Uses `ByteSpan` to model partially covered byte regions and reconstruct exact semantics from aligned sector loads/stores.
- Handles regular, masked, and HVX-predicated loads/stores; propagates metadata from source memory ops.

`HvxIdioms` specifics:
- Fixed-point multiply matcher `matchFxpMul` and lowerer `processFxpMul` / `processFxpMulChopped`, using HVX intrinsics such as `vmpyhvsrs`, `vmpyewuh`, `vmpyowh_*`, gather/scatter of split words, and multiword arithmetic.
- Gather/scatter recognizers `matchGather`, `matchScatter` and transformers `processVGather`, `processVScatter`.
- Masked load/store alignment improvers `processMLoad`, `processMStore` adjust parameter alignment attributes when analysis proves stronger alignment.
- Uses destination classification `DstQualifier` to reason about how gather results flow.

Dependencies/integration:
- Heavy use of LLVM IR analyses: `AliasAnalysis`, `AssumptionCache`, `DominatorTree`, `ScalarEvolution`, `TargetLibraryInfo`, `KnownBits`, `ValueTracking`, `VectorUtils`.
- Uses `HexagonSubtarget` and `HexagonTargetMachine` to select HVX intrinsics and vector lengths.
- Legacy pass wrapper `HexagonVectorCombineLegacy` wires required analyses and is registered as a `FunctionPass`.

Risks/study notes:
- This file is transformation-heavy and correctness-sensitive: moving/cloning memory-related IR across a block relies on `isSafeToMoveBeforeInBB`, alias checks, and custom metadata propagation.
- Gather/scatter lowering contains several explicit “underimplemented”/“unhandled” cases, especially for destination forms, constant-index materialization via allocas, and VTCM assumptions.
- The code makes strong HVX/VTCM assumptions, including a fixed default VTCM page size and the ability to reinterpret vector layouts via bitcasts/shuffles.
- `AlignVectors` can generate large synthesized IR and depends on subtle byte-lane accounting in `ByteSpan`; this is a prime area for semantic bugs.
- Some comments acknowledge limitations or FIXME behavior, e.g. predicated HVX memory offsets, temporary stack-based materialization for gather/scatter, and lack of support for some vector sizes/forms.
- `HvxIdioms::run()` iterates in reverse and may restart after rewrites/deletion; mutation ordering matters for stability and dead-instruction cleanup.
