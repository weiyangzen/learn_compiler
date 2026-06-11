## `sources/llvm-project/llvm/lib/CodeGen/StackFrameLayoutAnalysisPass.cpp`
Purpose: machine-function analysis pass that emits stack frame layout as optimization remarks, with CLI-friendly text plus structured YAML-style fields.

Important symbols/configuration:
- `StackFrameLayoutAnalysis::SlotType` classifies frame objects as `Spill`, `Fixed`, `VariableSized`, `StackProtector`, `Variable`.
- `SlotData` captures frame index, size, alignment, `StackOffset`, scalable flag, and sorting order.
- `run()` is gated by `isFunctionInPrintList()` and `Ctx.getDiagHandlerPtr()->isAnalysisRemarkEnabled(DEBUG_TYPE)`.
- `emitStackSlotRemark()` formats both fixed and scalable offsets; `emitSourceLocRemark()` attaches `DILocalVariable` location strings.
- Both legacy and new PM entrypoints are provided.

Dependencies:
- Machine IR/frame APIs: `MachineFunction`, `MachineFrameInfo`, `TargetFrameLowering`.
- Remarks infrastructure: `MachineOptimizationRemarkEmitter`, `MachineOptimizationRemarkAnalysis`.
- Debug metadata: `DILocalVariable`, `collectDebugValues()`.

Integration role:
- Pure analysis/reporting pass; preserves all.
- Uses `TargetFrameLowering::getFrameIndexReferenceFromSP()` when available so output reflects target-specific SP-relative addressing.

Risks:
- Variable-sized object ordering is intentionally approximate; comment says offsets are currently incorrect, so those are only forced to the end.
- Debug-slot mapping is reconstructed heuristically from stack-slot debug info plus store memoperands; incomplete debug data will under-report occupants.
- `getTypeString()` assumes all slots are classified; `Invalid` is unreachable.

Study notes:
- Good entry point for understanding LLVM frame-object taxonomy and remark emission patterns.
- The SP-relative offset abstraction matters for targets with scalable vectors or nontrivial frame lowering.

## `sources/llvm-project/llvm/lib/CodeGen/StackMapLivenessAnalysis.cpp`
Purpose: computes physical register live-out sets at `PATCHPOINT` instructions and materializes them as reg-live-out operands for stackmap consumers.

Important symbols/configuration:
- Hidden flag `-enable-patchpoint-liveness` can disable the pass.
- Requires `MachineFunctionProperties().setNoVRegs()`, so it runs after virtuals are gone.
- `calculateLiveness()` walks each MBB backward using `LivePhysRegs`.
- `addLiveOutSetToMI()` appends a `MachineOperand::CreateRegLiveOut`.
- `createRegisterMask()` allocates the mask from `MachineFunction` and lets the target tweak it via `TRI->adjustStackMapLiveOutMask()`.

Dependencies:
- `LivePhysRegs`, `MachineFrameInfo::hasPatchPoint()`, `TargetRegisterInfo`.
- Legacy machine pass infrastructure and LLVM statistics.

Integration role:
- Feeds later stackmap serialization by attaching live-out masks directly to patchpoint MIs.
- Preserves CFG and other analyses; only mutates patchpoint instructions when present.

Risks:
- Only handles `TargetOpcode::PATCHPOINT`, not generic stackmap/statepoint opcodes here.
- Assumes backward physreg liveness is sufficient at MBB granularity; no extra dataflow across blocks beyond `addLiveOuts(MBB)`.
- If target mask adjustment is wrong, runtime stackmap consumers get bad live-out metadata.

Study notes:
- This is the bridge between generic machine liveness and the `StackMaps` encoder.
- The statistics counters show intended debugging/coverage usage.

## `sources/llvm-project/llvm/lib/CodeGen/StackMaps.cpp`
Purpose: parses stackmap/patchpoint/statepoint machine operands and serializes LLVM stack map records into the target object file’s stackmap section.

Important symbols/configuration:
- Hidden option `-stackmap-version`, but constructor hard-fails unless version `3`.
- Operand helper classes: `StackMapOpers`, `PatchPointOpers`, `StatepointOpers`.
- `parseOperand()` recognizes `DirectMemRefOp`, `IndirectMemRefOp`, `ConstantOp`, physical register operands, and `RegLiveOut` masks.
- Large constants are interned into `ConstPool` and recorded as `ConstantIndex`.
- `recordStackMap`, `recordPatchPoint`, `recordStatepoint` all feed `recordStackMapOpers()`.
- Serialization path: `emitStackmapHeader()`, `emitFunctionFrameRecords()`, `emitConstantPoolEntries()`, `emitCallsiteEntries()`, `serializeToStackMapSection()`.

Dependencies:
- `AsmPrinter`, MC layer (`MCStreamer`, `MCExpr`, `MCObjectFileInfo`), `MachineInstr`, `MachineFrameInfo`, `TargetRegisterInfo`.
- Relies on live-out masks already attached to instructions.

Integration role:
- Central ABI/binary-format implementation for emitted stack map metadata.
- Computes per-function frame-size records and per-callsite location/live-out records.

Risks:
- Parsing is operand-layout-sensitive and assertion-heavy; malformed target opcode operand layouts will crash in asserts.
- Dwarf register mapping walks super-registers; targets must provide consistent DWARF mappings.
- Dynamic frame size is encoded as `UINT64_MAX`, so consumers must treat that as sentinel.
- Oversized location/live-out vectors degrade to an “invalid ID” record instead of hard failure.

Study notes:
- The file is the concrete encoding spec implementation; comments around emitted record formats are high value.
- Statepoint parsing is especially subtle because deopt args, gc pointers, gc maps, and allocas are packed into one MI operand stream.

## `sources/llvm-project/llvm/lib/CodeGen/StackProtector.cpp`
Purpose: determines when a function needs stack protection, records stack-layout classifications, and inserts prologue/epilogue IR for stack canary checks or defers parts to SelectionDAG.

Important symbols/configuration:
- Hidden flags: `-enable-selectiondag-sp`, `-disable-check-noreturn-call`.
- Analysis side: `SSPLayoutAnalysis::requiresStackProtector()` populates `SSPLayoutMap` with `MachineFrameInfo::SSPLK_*` categories.
- Detection helpers: `ContainsProtectableArray()`, `HasAddressTaken()`, `findStackProtectorIntrinsic()`.
- Insertion helpers: `getStackGuard()`, `CreatePrologue()`, `InsertStackProtectors()`, `CreateFailBB()`.
- Both new PM (`StackProtectorPass`) and legacy (`StackProtector`) implementations exist.

Dependencies:
- IR analyses/utilities: dominator tree, branch probabilities, `OptimizationRemarkEmitter`, EH personality helpers, libcall lowering.
- Target hooks: `TargetLowering::getIRStackGuard`, `getSSPStackGuardCheck`, `useStackGuardXorFP`, `insertSSPDeclarations`.

Integration role:
- Runs late enough to use target/libcall lowering details, but still at IR level.
- Writes layout metadata later copied into `MachineFrameInfo` via `SSPLayoutInfo::copyToMachineFrameInfo()`.

Risks:
- Funclet-based EH personalities are explicitly skipped.
- Strong-mode address-taken analysis is conservative and recursive through GEP/PHI/casts; false positives intentionally trigger protection.
- SelectionDAG/IR split is subtle: `HasPrologue` and `HasIRCheck` coordinate with later codegen to avoid double instrumentation.
- Noreturn call instrumentation depends on `DisableCheckNoReturn` and throwability.

Study notes:
- This file mixes policy, analysis, and IR rewriting; read `requiresStackProtector()` first, then `InsertStackProtectors()`.
- `HasAddressTaken()` is a key conservative escape analysis tailored to SSP heuristics, not a general alias analysis.

## `sources/llvm-project/llvm/lib/CodeGen/StackSlotColoring.cpp`
Purpose: reuses non-overlapping spill stack slots to reduce frame size, then rewrites frame references and performs small dead-store cleanup.

Important symbols/configuration:
- Hidden options: `-no-stack-slot-sharing`, `-ssc-dce-limit`.
- Core state: `SSIntervals`, `SSRefs`, `OrigAlignments`, `OrigSizes`, per-stack-ID `AllColors`/`UsedColors`/`NextColors`.
- `ColorAssignmentInfo` uses either a single `LiveInterval` or a lazily-constructed `LiveIntervalUnion` to test interference efficiently.
- Main flow: `ScanForSpillSlotRefs()`, `InitializeSlots()`, `ColorSlot()`, `ColorSlots()`, `RewriteInstruction()`, `RemoveDeadStores()`.

Dependencies:
- `LiveStacks`, `LiveIntervals`, `SlotIndexes`, `MachineBlockFrequencyInfo`, `MachineFrameInfo`, `PseudoSourceValueManager`.
- Preserves several RA-era analyses because some targets invoke this during split RA pipelines.

Integration role:
- Post-spill optimization over frame indices; updates both FI operands and `MachineMemOperand` pseudo-values.
- Removes unused stack objects from `MachineFrameInfo`.

Risks:
- Assumes ordering heuristic “smaller FI is better color” within each stack ID.
- Sharing is forbidden across different stack IDs; violation is asserted against.
- Dead-store elimination is intentionally local and simplistic; only adjacent load/store or trivial same-slot copies are removed.
- Manual `LiveIntervalUnion` placement/destruction via byte buffer is low-level and easy to misuse if refactored.

Study notes:
- The per-stack-ID coloring is important because LLVM frame objects can live in multiple logical stack regions.
- `SSRefs` exists because `MachineMemOperand` instances may be shared across instructions, so in-place retargeting must avoid cascading alias mistakes.

## `sources/llvm-project/llvm/lib/CodeGen/StaticDataAnnotator.cpp`
Purpose: module pass that applies profile-derived section prefixes to eligible globals using `StaticDataProfileInfo`.

Important symbols/configuration:
- Requires `StaticDataProfileInfoWrapperPass` and `ProfileSummaryInfoWrapperPass`.
- `runOnModule()` exits early if no profile summary exists.
- For each global, it checks `llvm::memprof::IsAnnotationOK(GV)` and then calls `GV.setSectionPrefix(SDPI->getConstantSectionPrefix(&GV, PSI))`.

Dependencies:
- Profile summary analysis and the shared static-data profile info wrapper.
- Legacy module pass infrastructure.

Integration role:
- Final annotation stage in a three-pass design: machine pass collects usage hotness, wrapper stores it, module pass writes section prefixes on IR globals.

Risks:
- Only updates globals allowed by `memprof::IsAnnotationOK`; others are silently ignored.
- Depends entirely on prior population of `StaticDataProfileInfo`; this file does not compute hotness itself.

Study notes:
- The large comment explains why this is split across machine/module passes in legacy PM.
- Minimal code, mostly orchestration.

## `sources/llvm-project/llvm/lib/CodeGen/StaticDataSplitter.cpp`
Purpose: machine-function pass that collects profile-guided hotness for jump tables, local globals, and constant-pool entries, storing results in `StaticDataProfileInfo`.

Important symbols/configuration:
- Requires MBPI, MBFI, PSI, and `StaticDataProfileInfoWrapperPass`.
- `runOnMachineFunction()` branches on profile availability; without profiles it still records “unknown” data references.
- `getConstant()` extracts annotatable constants from `global` or `cpi` machine operands.
- `partitionStaticDataWithProfiles()` tags jump-table hotness and accumulates optional block counts for constants.
- Statistics track hot/cold/unknown jump table counts.

Dependencies:
- Machine codegen analyses (`MachineBlockFrequencyInfo`, `MachineBranchProbabilityInfo`, jump table / constant pool APIs).
- `TargetLoweringObjectFile::getKindForGlobal()` for section-kind filtering.
- `StaticDataProfileInfo` as the cross-pass store.

Integration role:
- Producer half of the static-data partitioning pipeline; machine-level access pattern discovery happens here, module-level rewriting later in `StaticDataAnnotator`.

Risks:
- Only local-linkage `GlobalVariable`s are considered for global annotations.
- Constant-pool entries backed by machine-specific pool entries are skipped.
- Jump-table hotness is based on source MBB count, not per-instruction/data-access frequency; comment notes this approximation.

Study notes:
- `Changed` is mainly informational because the pass claims `setPreservesAll()`.
- The no-profile path still seeds the profile-info database with `std::nullopt` counts so later logic can distinguish seen-but-unknown data.

## `sources/llvm-project/llvm/lib/CodeGen/SwiftErrorValueTracking.cpp`
Purpose: limited mem2reg-style tracker that maps `swifterror` values from memory locations to virtual registers across the machine CFG.

Important symbols/configuration:
- Maps:
  - `VRegDefMap[(MBB, Value)]` for current downward-exposed defs.
  - `VRegUpwardsUse[(MBB, Value)]` for upward-exposed uses needing copies/phis.
  - `VRegDefUses[(Instruction,use/def bit)]` for per-IR-instruction vregs.
- Setup flow: `setFunction()`, `createEntriesInEntryBlock()`, `preassignVRegs()`, `propagateVRegs()`.
- `propagateVRegs()` inserts `COPY`, `PHI`, or `IMPLICIT_DEF` MIs as needed.

Dependencies:
- Target support via `TargetLowering::supportSwiftError()` and pointer register class lookup.
- Machine register creation/building APIs.

Integration role:
- Bridges IR `swifterror` semantics into explicit machine SSA values for later lowering/isel.
- Handles function swifterror arguments and `alloca`s marked `swiftalloc`/`swifterror` visible here.

Risks:
- Entire mechanism is target-gated; unsupported targets silently bypass it.
- Self-edges and unreachable blocks require special handling; unreachable upward uses get `IMPLICIT_DEF`.
- Assumes only one swifterror argument.

Study notes:
- `preassignVRegs()` classifies call-site swifterror args as both use and def; that is central to correctness.
- This is CFG-sensitive SSA construction, but limited to a very small domain of values.

## `sources/llvm-project/llvm/lib/CodeGen/SwitchLoweringUtils.cpp`
Purpose: shared switch-lowering utilities for SelectionDAG and GlobalISel, focused on case clustering, jump-table formation, and bit-test formation.

Important symbols/configuration:
- Utility functions: `getJumpTableRange()`, `getJumpTableNumCases()`, `sortAndRangeify()`.
- Major algorithms:
  - `findJumpTables()` does density checks, then dynamic programming to partition clusters into minimal dense regions.
  - `buildJumpTable()` emits jump-table metadata structures and a dispatch MBB.
  - `findBitTestClusters()` similarly partitions for bit-test lowering.
  - `buildBitTests()` aggregates masks per destination.
  - `computeSplitWorkItemInfo()` balances probability when building BST-style lowering.
- Uses `PartitionScores` to break ties in favor of better code shapes.

Dependencies:
- `TargetLowering` profitability hooks: `areJTsAllowed`, `isSuitableForJumpTable`, `isSuitableForBitTests`, `rangeFitsInWord`.
- `FunctionLoweringInfo`, `MachineJumpTableInfo`, `ProfileSummaryInfo`, `BlockFrequencyInfo`.

Integration role:
- Shared decision logic for lowering LLVM `switch` into jump tables, bit tests, or compare trees.
- Produces `JTCases` / `BitTestCases` records consumed by later target-specific lowering.

Risks:
- Heuristics are optimization-level-sensitive; several algorithms bail at `-O0`.
- Uses `std::memmove` on cluster storage during in-place compaction, so cluster object layout assumptions matter.
- Bit-test lowering is limited by pointer bit width and destination count.
- Comments note some known heuristic limitations, especially around dense consecutive ranges and bit-test partition optimality.

Study notes:
- Read `sortAndRangeify()` first; most later logic assumes sorted, merged range clusters.
- The DP in `findJumpTables()` is the core profitability algorithm and is explicitly linked to the cited paper.

## `sources/llvm-project/llvm/lib/CodeGen/TailDuplication.cpp`
Purpose: pass wrappers around `TailDuplicator`, for normal and early/pre-regalloc tail duplication.

Important symbols/configuration:
- `TailDuplicateBaseLegacy` owns a `TailDuplicator`, optional `MBFIWrapper`, and `PreRegAlloc` mode.
- Requires MBPI, lazy MBFI, and PSI.
- Legacy pass variants:
  - `TailDuplicateLegacy` (`PreRegAlloc=false`)
  - `EarlyTailDuplicateLegacy` (`PreRegAlloc=true`, clears `NoPHIs` property)
- New PM template `TailDuplicatePassBase<DerivedT, PreRegAlloc>` mirrors the same loop.

Dependencies:
- `TailDuplicator`, branch probability, optional profile summary and MBFI.
- Machine pass manager/property modifier machinery.

Integration role:
- Thin orchestration layer that initializes `TailDuplicator` and repeatedly calls `tailDuplicateBlocks()` to a fixed point.

Risks:
- Profiling controls whether MBFI is even built/passed through.
- Because duplication runs to convergence in a loop, profitability inside `TailDuplicator` must prevent pathological growth.

Study notes:
- Most real logic is in `TailDuplicator.cpp`; this file is mainly pass plumbing and PM compatibility.

## `sources/llvm-project/llvm/lib/CodeGen/TailDuplicator.cpp`
Purpose: utility implementing CFG tail duplication, including PHI repair, SSA repair, branch rewriting, and dead-block cleanup.

Important symbols/configuration:
- Tunables: `tail-dup-size`, `tail-dup-indirect-size`, `tail-dup-pred-size`, `tail-dup-succ-size`, `tail-dup-verify`, `tail-dup-limit`.
- Entry flow: `initMF()`, `tailDuplicateBlocks()`, `tailDuplicateAndUpdate()`.
- Profitability/safety checks: `shouldTailDuplicate()`, `isSimpleBB()`, `canCompletelyDuplicateBB()`, `canTailDuplicate()`.
- Mutation helpers: `processPHI()`, `duplicateInstruction()`, `updateSuccessorsPHIs()`, `appendCopies()`, `removeDeadBlock()`.
- SSA repair uses `MachineSSAUpdater` plus custom `SSAUpdateVals` bookkeeping.

Dependencies:
- Extensive Machine IR APIs: CFG, PHIs, branch analysis/insertion, register classes, SSA updater, size opts, profile hooks.
- Relies on `TargetInstrInfo` branch analysis being accurate except where explicitly guarded.

Integration role:
- Core reusable engine behind pass wrappers and potentially layout-time duplication.
- Handles both pre-regalloc and post-regalloc modes, with much stricter SSA/PHI handling pre-regalloc.

Risks:
- Many target-specific corner cases are explicitly blocked: unanalyzable fallthroughs, convergent ops, calls/returns pre-regalloc, `INLINEASM_BR`, Darwin CFI duplication, PHIs with subregs.
- CFG/SSA updates are intricate; partial duplication of loop headers is handled by synthetic copies into unduplicated predecessors.
- Simple-block fast path and merge-with-layout-predecessor path have different semantics and must stay aligned with PHI updates.

Study notes:
- `shouldTailDuplicate()` encodes most policy; `tailDuplicate()` encodes mechanics.
- The file is full of bug-avoidance checks documented inline, useful for understanding historical failure modes.

## `sources/llvm-project/llvm/lib/CodeGen/TargetFrameLoweringImpl.cpp`
Purpose: default implementation of target frame-lowering hooks for stack/frame index addressing, callee-save decisions, CFA support, and CSR spill/restore helpers.

Important symbols/configuration:
- Addressing helpers:
  - `getFrameIndexReference()` returns frame-reg-relative offset using `MachineFrameInfo` stack size, local area offset, and offset adjustment.
  - `getFrameIndexReferenceFromSP()` returns an analysis-friendly entry-SP-relative offset.
- Callee-save logic:
  - `getCalleeSaves()`, `determineCalleeSaves()`, `enableCalleeSaveSkip()`.
  - Considers IPRA, naked functions, noreturn+nounwind skip, `callsUnwindInit()`, and physreg modification.
- Other hooks: `enableCFIFixup()`, `needsFrameIndexResolution()`, `allocateScavengingFrameIndexesNearIncomingSP()`, `isSafeForNoCSROpt()`.
- Default CFA accessors `getInitialCFAOffset/Register()` are unimplemented and `llvm_unreachable`.

Dependencies:
- `MachineFrameInfo`, `MachineRegisterInfo`, `TargetRegisterInfo`, `TargetInstrInfo`, `TargetMachine`, `MCAsmInfo`, function attributes.

Integration role:
- Base implementation used by targets unless overridden.
- Directly supports stack analysis passes like stack-frame-layout reporting via SP-relative offsets.

Risks:
- Several methods are intentionally conservative defaults; targets with unusual frame layouts must override them.
- `getInitialCFAOffset/Register()` are hard traps if called without target implementation.
- CSR optimization safety relies on function attributes and tail-call user scanning, not deeper whole-program proof.

Study notes:
- This file is the baseline contract between generic codegen and target frame-lowering implementations.
- The distinction between “real codegen reference” and “analysis SP-relative reference” is important and visible here.
