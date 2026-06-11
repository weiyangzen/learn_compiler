## `sources/llvm-project/llvm/lib/CodeGen/BasicBlockSectionsProfileReader.cpp`
- Purpose: implements the reader/pass for `-basic-block-sections` profiles, loading per-function BB clustering, cloning paths, CFG edge counts/hashes, and prefetch metadata from a text file into `ProgramOptimizationProfile`.
- Important symbols/configuration: `parseUniqueBBID` parses `bbid[.cloneid]`; `ReadProfile` dispatches by optional `vN` header to `ReadV0Profile` or `ReadV1Profile`; `doInitialization(Module&)` builds `FunctionNameToDIFilename` from `DISubprogram`/`DICompileUnit` before parsing. V1 supports specifiers `m/f/c/p/g/h/t/i`; V0 uses `!func` and `!!bb...`.
- Dependencies/integration: depends on `MemoryBuffer`, `LineIterator`, `UniqueBBID`, debug-info filenames, and LLVM pass plumbing (`BasicBlockSectionsProfileReaderWrapperPass`, analysis key). Query helpers (`getClusterInfoForFunction`, `getClonePathsForFunction`, `getEdgeCount`, prefetch accessors) are the integration surface for later CodeGen passes.
- Risks/study notes: parsing is strict and aborts via `report_fatal_error` on malformed or duplicate entries; aliasing is normalized via `FuncAliasMap`/`getAliasName`, so name-to-profile resolution matters; matching internal-linkage functions relies only on debug-info filename equality, which is intentionally narrow.

## `sources/llvm-project/llvm/lib/CodeGen/BasicTargetTransformInfo.cpp`
- Purpose: supplies the minimal target-independent `BasicTTIImpl` constructor and defines the hidden `partial-unrolling-threshold` option used by the shared TTI template.
- Important symbols/configuration: `PartialUnrollingThreshold` is a global `cl::opt<unsigned>` defaulting to `0`; `BasicTTIImpl::BasicTTIImpl` initializes `BaseT`, caches `TargetSubtargetInfo`, and grabs `TargetLowering`.
- Dependencies/integration: sits between `TargetMachine`, `Function`, and `BasicTTIImpl.h`; targets include/specialize this implementation rather than reimplementing the whole TTI query set.
- Risks/study notes: this file is intentionally small; the real behavior lives in `BasicTTIImpl.h` and target overrides, so this is mainly constructor/configuration glue.

## `sources/llvm-project/llvm/lib/CodeGen/BranchFolding.cpp`
- Purpose: implements machine-level CFG cleanup after register allocation: tail merging, branch simplification/forwarding, dead block removal, common-code hoisting, and some tail-call folding.
- Important symbols/configuration: legacy and new-PM entrypoints (`BranchFolderLegacy`, `BranchFolderPass::run`); knobs `enable-tail-merge`, `tail-merge-threshold`, `tail-merge-size`; core methods `OptimizeFunction`, `TailMergeBlocks`, `OptimizeBranches`, `HoistCommonCode`. Statistics include `NumDeadBlocks`, `NumBranchOpts`, `NumTailMerge`, `NumHoist`, `NumTailCalls`.
- Dependencies/integration: uses `MachineFunction`, `MachineBranchProbabilityInfo`, `MachineBlockFrequencyInfo`, `ProfileSummaryInfo`, `MachineLoopInfo`, jump table info, liveness (`LivePhysRegs`), EH-scope tracking, and many `TargetInstrInfo` hooks (`analyzeBranch`, `reverseBranchCondition`, `ReplaceTailWithBranchTo`, etc.). It preserves/updates machine CFG shape for downstream codegen.
- Risks/study notes: correctness depends heavily on analyzable branches, EH scope compatibility, and live-in repair when merging/splitting blocks; many heuristics are layout-sensitive (`AfterBlockPlacement`) and size/profile-sensitive; the file mixes profitability logic with CFG surgery, so tracing one transform end-to-end is the best way to study it.

## `sources/llvm-project/llvm/lib/CodeGen/BranchFolding.h`
- Purpose: declares the `BranchFolder` utility used by both pass managers.
- Important symbols/configuration: state includes `MergePotentials`, `SameTails`, `EHScopeMembership`, `EnableTailMerge`, `EnableHoistCommonCode`, `MinCommonTailLength`, and cached analyses/interfaces (`MBFIWrapper`, `MBPI`, `PSI`, `TII`, `TRI`, `MRI`, `MLI`).
- Dependencies/integration: exposes only `OptimizeFunction`; all detailed transforms are private helpers (`replaceTailWithBranchTo`, `SplitMBBAt`, `ComputeSameTails`, `OptimizeBlock`, `HoistCommonCodeInSuccs`, etc.), matching the implementation file closely.
- Risks/study notes: this header makes the class stateful across one optimization run, so understanding member invariants is important; `MergePotentialsElt` and `SameTailElt` are central to the tail-merging algorithm.

## `sources/llvm-project/llvm/lib/CodeGen/BranchRelaxation.cpp`
- Purpose: relaxes out-of-range machine branches by rewriting conditional branches, inserting trampolines, splitting blocks, or materializing indirect/unconditional long branches.
- Important symbols/configuration: internal `BranchRelaxation` class maintains per-block `BasicBlockInfo { Offset, Size }`, `TrampolineInsertionPoint`, `RelaxedUnconditionals`, `RegScavenger`, and methods `scanFunction`, `isBlockInRange`, `fixupConditionalBranch`, `fixupUnconditionalBranch`, `relaxBranchInstructions`.
- Dependencies/integration: depends on target sizing/range hooks (`getInstSizeInBytes`, `isBranchOffsetInRange`, `insertBranch`, `insertIndirectBranch`), section placement (`MBBSectionID`), live-ins/liveness repair, and block renumbering. It runs until no more branches need relaxation.
- Risks/study notes: block offsets are maintained approximately during edits and globally recomputed after any change; cross-section hot/cold handling is special-cased with trampolines; restore blocks for indirect branches can perturb CFG and section boundaries, so this pass is easy to break with target-specific branch semantics.

## `sources/llvm-project/llvm/lib/CodeGen/BreakFalseDeps.cpp`
- Purpose: mitigates false physical-register dependencies after RA by retargeting undef uses or inserting target-specific dependency breakers for partial defs/undef reads.
- Important symbols/configuration: `BreakFalseDeps` pass requires `ReachingDefInfoWrapperPass` and `NoVRegs`; key methods are `processDefs`, `pickBestRegisterForUndef`, `shouldBreakDependence`, and the expensive backward pass `processUndefReads`.
- Dependencies/integration: uses `ReachingDefInfo` clearance metrics, `RegisterClassInfo` register ordering, `LivePhysRegs` for exact backward liveness, and target hooks `getUndefRegClearance`, `getPartialRegUpdateClearance`, `breakPartialRegDependency`.
- Risks/study notes: only reachable blocks are processed because `ReachingDefAnalysis` ignores dead ones; min-size functions skip instruction-inserting fixes; renamability, tied operands, and multi-root regunits block some rewrites, so behavior is intentionally conservative.

## `sources/llvm-project/llvm/lib/CodeGen/CFGuardLongjmp.cpp`
- Purpose: inserts post-instruction symbols after `_setjmp`-like calls and records them as valid longjmp targets for Control Flow Guard metadata emission.
- Important symbols/configuration: gated by module `ControlFlowGuardMode` and `callsFunctionThatReturnsTwice()`; `runOnMachineFunction` collects call instructions whose global callee has `ReturnsTwice`, then assigns `$cfgsj_<func><n>` via `setPostInstrSymbol` and `addLongjmpTarget`.
- Dependencies/integration: uses `MachineFunction`, `MachineInstr`, `MachineOperand`, module attributes, and `MCSymbol` creation from the machine context. This is a narrowly scoped machine pass feeding later object emission.
- Risks/study notes: detection only handles calls discoverable through global operands; indirect calls or other target-specific encodings are not covered by this implementation.

## `sources/llvm-project/llvm/lib/CodeGen/CFIFixup.cpp`
- Purpose: repairs unwind-state discontinuities introduced by final block layout by inserting `.cfi_remember_state`/`.cfi_restore_state` or recreating prologue CFI state at block entries.
- Important symbols/configuration: `findPrologueEnd`, `computeBlockInfo`, `fixupBlock`, `insertRememberRestorePair`, and `cloneCfiPrologue`; `BlockFlags` tracks reachability plus frame-state properties (`StrongNoFrameOnEntry`, `HasFrameOnEntry/Exit`).
- Dependencies/integration: relies on `TargetFrameLowering` hooks `enableCFIFixup`, `enableFullCFIFixup`, and `resetCFIToInitialState`; uses section boundaries (`MBBSectionID`) and physical block order rather than pure CFG order for final unwind-table correctness.
- Risks/study notes: the file documents strict preconditions: prologue/epilogue structure, no CFI in loops, self-contained epilogues; known limitations include epilogues laid out before prologue and split SP/frame-pointer adjustments.

## `sources/llvm-project/llvm/lib/CodeGen/CFIInstrInserter.cpp`
- Purpose: computes CFA/CSR-save state at basic-block boundaries, verifies predecessor/successor consistency, and inserts compensating CFI instructions at block starts when layout breaks linear unwind assumptions.
- Important symbols/configuration: hidden flag `verify-cfiinstrs`; per-block `MBBCFAInfo` records incoming/outgoing CFA register/offset and CSR-saved bitsets; `CSRSavedLocation` tracks where a callee-saved register lives (`Register` or `CFAOffset`).
- Dependencies/integration: consumes existing `CFI_INSTRUCTION`s from `MachineFunction::getFrameInstructions()`, uses `TargetFrameLowering` for initial CFA and full-section callee-saved frame moves, and inserts new `TargetOpcode::CFI_INSTRUCTION` MIs with `BuildMI`.
- Risks/study notes: `calculateOutgoingCFAInfo` explicitly does not fully support `cfi_llvm_def_aspace_cfa` or general `remember_state`/`restore_state`; propagation is a simple forward successor walk from entry, so assumptions about entry-based CFA state are important.

## `sources/llvm-project/llvm/lib/CodeGen/CMakeLists.txt`
- Purpose: defines the `LLVMCodeGen` component library, optional ML/TensorFlow model compilation/linkage, include/header settings, and subdirectories for `SelectionDAG`, `AsmPrinter`, `MIRParser`, and `GlobalISel`.
- Important symbols/configuration: optional ML path variables `LLVM_RAEVICT_MODEL_PATH_DEFAULT` and `LLVM_RAEVICT_MODEL_CURRENT_URL`; `tf_find_and_compile(...)` builds the register-allocation eviction model when `LLVM_HAVE_TF_AOT` is set; `MLLinkDeps`, `GeneratedMLSources`, and `MLDeps` are threaded into the library.
- Dependencies/integration: explicitly lists all translation units in `LLVMCodeGen`, including every file in this work item; links against major LLVM components (`Analysis`, `Core`, `MC`, `Target`, etc.) and pthread/ML extras.
- Risks/study notes: this is the build integration point for CodeGen; ML-enabled builds materially change generated sources and link deps, so configuration drift here affects both buildability and feature presence.

## `sources/llvm-project/llvm/lib/CodeGen/CalcSpillWeights.cpp`
- Purpose: computes spill weights and register-allocation hints for virtual registers, including rematerialization discounts and copy-based hint ordering.
- Important symbols/configuration: `VirtRegAuxInfo::calculateSpillWeightsAndHints`, `calculateSpillWeightAndHint`, `weightCalcHelper`; helpers `copyHint`, `isRematerializable`, `allUsesAvailableAt`, `isLiveAtStatepointVarArg`, `canMemFoldInlineAsm`.
- Dependencies/integration: relies on `LiveIntervals`, `VirtRegMap`, `MachineLoopInfo`, `MBFI`, `ProfileSummaryInfo`, `TargetInstrInfo`, `TargetRegisterInfo`, and `MachineRegisterInfo` hint APIs. Spillability and weight directly feed register allocation heuristics.
- Risks/study notes: several non-obvious penalties/bonuses exist: loop-exiting live-outs get a 3x boost, rematerializable intervals get 0.5x, hinted intervals 1.01x; zero-length intervals may be marked unspillable unless live at reg masks/statepoint varargs/inline asm fold sites.

## `sources/llvm-project/llvm/lib/CodeGen/CallingConvLower.cpp`
- Purpose: implements `CCState`, the shared utility for assigning calling-convention locations for formal args, call operands/results, returns, byval handling, and musttail forwarding analysis.
- Important symbols/configuration: constructor initializes `UsedRegs`, `StackSize`, and alignment state; key APIs include `HandleByVal`, `MarkAllocated`, `AnalyzeFormalArguments`, `AnalyzeReturn`, `AnalyzeCallOperands`, `AnalyzeCallResult`, `getRemainingRegParmsForType`, `analyzeMustTailForwardedRegisters`, and `resultsCompatible`.
- Dependencies/integration: heavily uses target hooks via `TargetLowering`, `TargetRegisterInfo`, and client-provided `CCAssignFn`; it updates `MachineFrameInfo` max alignment and accumulates `CCValAssign` records used by lowering.
- Risks/study notes: register-allocation tracking is alias-aware; `getRemainingRegParmsForType` intentionally leaves probed regs marked allocated while rewinding stack/location state; compatibility checks compare actual assigned locations, not just CC IDs.

## `sources/llvm-project/llvm/lib/CodeGen/CodeGen.cpp`
- Purpose: central pass-registration function for the CodeGen library.
- Important symbols/configuration: `initializeCodeGen(PassRegistry&)` calls the generated/declared `initialize*Pass` entrypoints for a large set of legacy and analysis passes, including the passes covered elsewhere in this work item.
- Dependencies/integration: depends only on `InitializePasses.h` and `PassRegistry.h`, but functionally wires the whole library into LLVM’s pass registry.
- Risks/study notes: this file is pure initialization glue; when a pass exists but is not registered here, legacy pass creation/lookup paths can fail even if the implementation compiles.

## `sources/llvm-project/llvm/lib/CodeGen/CodeGenCommonISel.cpp`
- Purpose: hosts utility code shared by SelectionDAG and GlobalISel, mainly stack-protector block-splitting support, FP class-test inversion heuristics, and limited debug-info salvage.
- Important symbols/configuration: `StackProtectorDescriptor::addSuccessorMBB`, `findSplitPointForStackProtector`, `invertFPClassTestIfSimpler`, `salvageDebugInfoForDbgValue`; helper `MIIsInTerminatorSequence` recognizes copies/implicit defs/debug ops and selected `G_*` ops that belong to terminator-copy sequences.
- Dependencies/integration: uses `MachineBasicBlock`, `MachineFunction`, `TargetInstrInfo`, `TargetOpcode`, `BranchProbabilityInfo`, and `DIExpression`. The salvage path currently only understands `COPY` and `G_TRUNC`.
- Risks/study notes: stack-protector splitting is sensitive to ABI-mandated physical-register copy sequences and tail-call frame-setup/destroy patterns; debug salvage is intentionally narrow and capped by expression-size limits, so most transformations are not salvageable here.
