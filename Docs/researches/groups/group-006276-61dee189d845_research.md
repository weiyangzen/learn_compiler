## `sources/llvm-project/llvm/lib/CodeGen/CodeGenTargetMachineImpl.cpp`
- Purpose: wires `CodeGenTargetMachineImpl` to LLVM’s MC/codegen stack by initializing target MC metadata, building the standard codegen pass pipeline, and creating assembly/object/null output streamers.
- Important symbols: hidden CLI flags `trap-unreachable` and `no-trap-after-noreturn`; `initAsmInfo`; `addPassesToGenerateCode`; `createMCStreamer`; `addPassesToEmitFile`; `addPassesToEmitMC`.
- Dependencies: target-provided factories from `Target`/`TargetRegistry` (`createMCRegInfo`, `createMCInstrInfo`, `createMCAsmInfo`, `createMCCodeEmitter`, `createMCAsmBackend`, `createAsmPrinter`, streamers), pass infrastructure (`PassManagerBase`, `TargetPassConfig`, `MachineModuleInfoWrapperPass`), and analysis setup (`TargetLibraryInfo`, `RuntimeLibraryInfoWrapper`).
- Integration role: this is the central handoff from `TargetMachine` configuration to concrete backend execution; it installs target/library/runtime passes, invokes global target pass-config callbacks, and decides whether to finish with asm/object emission or MIR printing.
- Risks: many target factory calls are nullable/failable; object emission hard-fails if code emitter/backend are unavailable, and MC asm option strings can reject with `StringError`. `addPassesToEmitMC` also mutates `Options.MCOptions.EmitDwarfUnwind` to `Always` for JIT, so callers rely on that side effect.
- Study notes: the control split is “common codegen passes first, then either full pipeline + `AsmPrinter` or limited pipeline + MIR printer”; `CodeGenFileType::Null` is explicitly for testing/perf, not user output.

## `sources/llvm-project/llvm/lib/CodeGen/CommandFlags.cpp`
- Purpose: defines shared codegen CLI flags for tools like `llc`/`opt`, exposes typed accessors in `llvm::codegen`, and converts flag state into `TargetOptions`, target CPU/features, and `TargetMachine` creation inputs.
- Important symbols: accessor macros `CGOPT`/`CGLIST`/`CGOPT_EXP`; registrar classes `RegisterCodeGenFlags`, `RegisterMTuneFlag`, `RegisterSaveStatsFlag`; `InitTargetOptionsFromCodeGenFlags`; `setFunctionAttributes`; `createTargetMachineForTriple`; statistics helpers.
- Configuration surface is large: relocation/code model, exception model, file type, FP behavior, sectioning, TLS, debug tuning, vector library, XCOFF/AIX options, integrated assembler, BB sections, machine-function splitting, stack-size/addrsig/callgraph emission, and stats saving.
- Dependencies: LLVM command-line library, host CPU/feature detection, `TargetRegistry`, `SubtargetFeatures`, IR attributes/intrinsics, MC target option flags, filesystem/path helpers for stats output.
- Integration role: this file is the canonical bridge from process-level flags to per-module/per-function backend configuration. `setFunctionAttributes` appends or injects IR function attrs, while `InitTargetOptionsFromCodeGenFlags` fills `TargetOptions` consumed by backend construction.
- Risks: registration is required before any getter call (`assert(NAME##View)`), so tool startup order matters. Some flags have “explicit vs default-from-triple” semantics via `std::optional`, and `basic-block-sections` may silently degrade to `List` mode with an error printed if the function list file cannot be loaded.
- Study notes: “native” CPU handling is split: `getCPUStr`/`getTuneCPUStr` use `sys::getHostCPUName`, while `getFeaturesStr`/`getFeatureList` separately query host features and merge `-mattr`.

## `sources/llvm-project/llvm/lib/CodeGen/ComplexDeinterleavingPass.cpp`
- Purpose: identifies IR patterns representing complex arithmetic over interleaved vectors, builds a graph of “composite nodes”, and rewrites matched subgraphs into target-supported complex intrinsics or equivalent IR.
- Important symbols: hidden flag `enable-complex-deinterleaving`; `ComplexValue`/`DenseMapInfo`; `ComplexDeinterleavingCompositeNode`; `ComplexDeinterleavingGraph`; legacy and new-pass entry points; recognition helpers such as `identifyPartialMul`, `identifyAdd`, `identifySymmetricOperation`, `identifyReassocNodes`, `identifyDeinterleave`, `identifySplat`, `identifyReductionNodes`, and replacement helpers `replaceNode`/`processReduction*`.
- Dependencies: target hooks from `TargetLowering` (`isComplexDeinterleavingSupported`, `isComplexDeinterleavingOperationSupported`, `createComplexDeinterleavingIR`), `TargetLibraryInfo`, IR pattern matching, vector intrinsics (`vector_interleave/deinterleave`, partial reductions), CFG-local cleanup, and target pass registration.
- Integration role: runs per function, scanning each basic block for factor-2 patterns first and factor-4 only if no changes were made. It acts as a target-gated canonicalizer from scalarized/vector-shuffle complex arithmetic into backend-friendly complex operations.
- Visible matching logic covers fixed-width shuffle masks, deinterleave/interleave intrinsics, splats, complex add/partial multiply rotations, reassociated expressions under FMF `reassoc`, reduction PHIs, predicated selects, and dot-product-like partial reductions.
- Risks: transformation is intentionally conservative. It rejects graphs with outside users, missing deinterleave roots, inconsistent fast-math flags, multiple uses on intermediate muls, unsupported target operations, incompatible types, or ambiguous reductions. The visible code also contains a suspicious `if (!RealShuffle || !ImagShuffle)` branch followed by dereferencing `RealShuffle`/`ImagShuffle`, which would be unsafe if one side were null.
- Study notes: caching is by `ComplexValues`, not by instruction identity alone; replacement is recursive and stores `ReplacementNode` to deduplicate emission. Reduction handling is more invasive than normal roots because it rewrites PHIs, exit reductions, and loop-carried state.

## `sources/llvm-project/llvm/lib/CodeGen/CriticalAntiDepBreaker.cpp`
- Purpose: implements post-register-allocation anti-dependence breaking along a scheduling region’s critical path by renaming physical registers when safe.
- Important symbols: `CriticalAntiDepBreaker::StartBlock`, `Observe`, `PrescanInstruction`, `ScanInstruction`, `BreakAntiDependencies`, `isNewRegClobberedByRefs`, `findSuitableFreeRegister`, and helper `CriticalPathStep`.
- Dependencies: machine scheduling (`SUnit`, `SDep`, `ScheduleDAG`), machine liveness state (`MachineInstr`, `MachineOperand`, `MachineRegisterInfo`), target register/instruction metadata (`TargetRegisterInfo`, `TargetInstrInfo`, `RegisterClassInfo`), and debug-value updating from the base anti-dep framework.
- Integration role: used by post-RA scheduling to shorten the critical path heuristically instead of globally renaming everywhere. It tracks live physregs bottom-up with `KillIndices`, `DefIndices`, `Classes`, `RegRefs`, and `KeepRegs`.
- Safety policy is conservative: ignores debug/kill pseudos, avoids calls/predicated/special-reg-allocation instructions, rejects tied/aliased/multi-class live ranges, forbids non-allocatable regs, and refuses renames if the prospective replacement is clobbered, overlaps forbidden defs, or would recreate the same anti-dep immediately.
- Risks: correctness depends on liveness reconstruction being conservative enough after rescheduling. The code explicitly compensates for stale region boundaries in `Observe`, but subtle target behaviors like predication, regmasks, early-clobbers, inline asm, and tied operands remain high-risk areas.
- Study notes: the “last replacement register” heuristic is important; it prevents repeatedly renaming `A` to the same `B` and recreating anti-dependencies farther up the same path.

## `sources/llvm-project/llvm/lib/CodeGen/CriticalAntiDepBreaker.h`
- Purpose: declares the `CriticalAntiDepBreaker` post-RA anti-dependence breaker and its state layout.
- Important symbols: inheritance from `AntiDepBreaker`; public lifecycle methods `StartBlock`, `BreakAntiDependencies`, `Observe`, `FinishBlock`; private helpers mirroring the `.cpp` implementation.
- Dependencies: `BitVector`, base anti-dep support, machine-code forward declarations, STL `map`/`vector`.
- Integration role: defines the per-block/per-region state needed by the scheduler: register-class consistency (`Classes`), live-range references (`RegRefs`), liveness indices (`KillIndices`, `DefIndices`), and immutable/live constraints (`KeepRegs`).
- Risks: header/file mismatch is worth noticing. `AllocatableSet` is declared as a `const BitVector` but is not initialized in the `.cpp` constructor shown and is not referenced there; if this declaration reflects the real build, it would force construction concerns or indicate stale/dead interface state.
- Study notes: this header makes clear the class is physreg-oriented, not SSA-vreg-oriented; all interesting rename legality is computed from target register topology and machine operands.

## `sources/llvm-project/llvm/lib/CodeGen/DFAPacketizer.cpp`
- Purpose: implements DFA-based packet formation for VLIW targets and the default scheduler scaffolding used to derive packetization legality from schedule classes and resource states.
- Important symbols: hidden flag `dfa-instr-limit`; `DFAPacketizer::{canReserveResources,reserveResources,getUsedResources}`; `DefaultVLIWScheduler`; `VLIWPacketizerList::{PacketizeMIs,endPacket,alias,addMutation}`.
- Dependencies: auto-generated schedule-class action tables (`ItinActions`) and DFA/NFA state machine `A`, machine scheduler DAGs, alias analysis, bundle utilities (`finalizeBundle`), target instruction hooks (`CreateTargetScheduleState`), and packetizer overridable policies such as `isSoloInstruction`, `ignorePseudoInstruction`, `shouldAddToPacket`, `isLegalToPacketizeTogether`, `isLegalToPruneDependencies`, and `addToPacket`.
- Integration role: packetization runs over a selected machine-basic-block region, first builds/schedules a DAG, then walks instructions in order, using the resource tracker plus dependency pruning to decide bundle boundaries and finalize bundles in-place.
- Risks: resource availability alone is insufficient; packet legality depends on target hook behavior and the MI-to-SUnit map being complete. Alias helpers conservatively return true when location/size metadata is missing, which can reduce packetization opportunities.
- Study notes: `getUsedResources` reconstructs per-instruction resource deltas from cumulative NFA paths, which is useful when reading debug dumps of finalized packets.

## `sources/llvm-project/llvm/lib/CodeGen/DeadMachineInstructionElim.cpp`
- Purpose: performs a simple machine-level dead instruction elimination pass by scanning blocks bottom-up with live physical-register tracking.
- Important symbols: `DeadMachineInstructionElimImpl::{runImpl,eliminateDeadMI}`, legacy `MachineFunctionPass`, and new-pass `DeadMachineInstructionElimPass`.
- Dependencies: `LiveRegUnits`, `MachineInstr::isDead`, post-order CFG traversal, pass registration utilities, and machine-function analysis preservation helpers.
- Integration role: runs after machine instructions exist, deleting trivially dead non-debug instructions and iterating again when PHI deletion may expose newly dead code in predecessor blocks.
- Risks: the pass is intentionally shallow; it relies on `MachineInstr::isDead` and live-reg tracking rather than deeper dataflow. Debug-value references are not fixed here and are deferred to later live debug variable analysis.
- Study notes: `NeedAnotherIteration` is driven only by deleted PHIs and predecessor revisiting, so the pass is optimized for cheap repeated cleanup rather than a full global fixed-point over all instructions.

## `sources/llvm-project/llvm/lib/CodeGen/DetectDeadLanes.cpp`
- Purpose: analyzes subregister lane usage/definition through COPY-like instructions and marks machine operands as dead defs or undef uses when lane-level information proves it.
- Important symbols: `DeadLaneDetector`, `VRegInfo` state (`DefinedLanes`, `UsedLanes`), `lowersToCopies`, `isCrossCopy`, lane transfer helpers (`transferUsedLanes*`, `transferDefinedLanes*`), initialization helpers, `computeSubRegisterLaneBitInfo`, and `DetectDeadLanes::modifySubRegisterOperandStatus`.
- Dependencies: machine SSA virtual-register metadata, target subregister lane-mask composition APIs, COPY-like opcodes (`COPY`, `PHI`, `INSERT_SUBREG`, `REG_SEQUENCE`, `EXTRACT_SUBREG`), pass managers, and debug logging.
- Integration role: this is a correctness pass when subregister liveness is enabled; it exposes hidden dead defs/undef values before later passes like coalescing depend on accurate operand flags.
- The analysis is a bidirectional worklist dataflow over virtual registers defined by COPY-like instructions. It seeds initial lane info from defs/uses, propagates used lanes backwards to sources and defined lanes forwards to copy results, then rewrites operand flags and may rerun if cross-copy undef marking changes the graph.
- Risks: cross-register-class copies are explicitly problematic because lane mappings may be meaningless; the code treats those conservatively and may require extra iterations. PATCHPOINT is special-cased because its declared defs are unreliable.
- Study notes: if `subRegLivenessEnabled()` is false, the pass exits immediately; that guard is central to understanding when this logic matters.

## `sources/llvm-project/llvm/lib/CodeGen/DroppedVariableStatsMIR.cpp`
- Purpose: gathers before/after MIR debug-variable presence around passes and computes “dropped variable” statistics for machine functions.
- Important symbols: `runBeforePass`, `runAfterPass`, `runOnMachineFunction`, `calculateDroppedVarStatsOnMachineFunction`, `visitEveryInstruction`, and `visitEveryDebugRecord`.
- Dependencies: `MachineFunction`, MIR debug instructions (`isDebugInstr`, `isDebugValueLike`, `getDebugVariable`, `getDebugLoc`), and inherited bookkeeping utilities such as `DebugVariablesStack`, `populateVarIDSetAndInlinedMap`, `updateDroppedCount`, and `calculateDroppedStatsAndPrint`.
- Integration role: intended as pass instrumentation, not transformation. It snapshots debug variable records around each MIR pass except `"Debug Variable Analysis"` and attributes losses to the pass name.
- Risks: stats quality depends on debug locations/scopes being present and on the external helper stack being correctly set up and cleaned up per pass. The code only inspects MIR-visible debug records and instruction debug locs.
- Study notes: `visitEveryInstruction` searches non-debug instructions for matching scopes/inlined-at chains, while `visitEveryDebugRecord` collects the DBG_VALUE-like baseline; this split explains how “dropped” is inferred rather than directly observed.

## `sources/llvm-project/llvm/lib/CodeGen/DwarfEHPrepare.cpp`
- Purpose: rewrites DWARF-style `resume` IR into target-appropriate unwind runtime calls and prunes resumes that cannot be reached from cleanup landing pads.
- Important symbols: `DwarfEHPrepare::{GetExceptionObject,pruneUnreachableResumes,InsertUnwindResumeCalls,run}`, `prepareDwarfEH`, legacy/new pass wrappers, and statistics counters for resumes and cleanup landing pads.
- Dependencies: EH personality classification, `LibcallLoweringInfo`, dominator-tree updating, CFG reachability/simplification, `TargetTransformInfo`, target triple EHABI checks, and IR building (`ResumeInst`, `LandingPadInst`, `CallInst`, `PHINode`, `UnreachableInst`).
- Integration role: runs during IR-to-codegen preparation, after personality/libcall information is available. It normalizes multiple resume sites into either direct tail blocks or a shared `unwind_resume` block calling `_Unwind_Resume` or `__cxa_end_cleanup` on EHABI-compatible GNU C++ personalities.
- Risks: unreachable-resume pruning only happens with optimization enabled and requires DT/TTI support. Correct extraction of the exception object depends on recognizing a narrow aggregate-building pattern; otherwise it falls back to `extractvalue`.
- Study notes: the single-resume fast path avoids creating a PHI/block. Debug-location synthesis on the generated unwind call is deliberate to satisfy verifier requirements when debug-info-bearing functions call debug-info-bearing runtime functions.

## `sources/llvm-project/llvm/lib/CodeGen/EHContGuardTargets.cpp`
- Purpose: machine-function pass that records valid Windows EH continuation targets by attaching/collecting symbols from EH continuation target blocks.
- Important symbols: `EHContGuardTargets::runOnMachineFunction`, statistic `EHContGuardTargetsFound`, and factory `createEHContGuardTargetsPass`.
- Dependencies: `MachineFunction`, `MachineBasicBlock`, `MachineModuleInfo`/pass registration, and module flag lookup via `getModuleFlag("ehcontguard")`.
- Integration role: this is a small enabling pass for `/guard:ehcont`; it only runs meaningfully when the module flag is set and the function reports EH continuation targets, then pushes each target symbol into `MachineFunction` metadata for later table emission.
- Risks: behavior is entirely gated by preexisting `MBB.isEHContTarget()`/`MBB.getEHContSymbol()` annotations and `MF.hasEHContTarget()`. If earlier phases fail to mark targets, this pass becomes a no-op.
- Study notes: despite the comments mentioning `catchret`, the implementation is broader in terms of “EH continuation targets”; the real output is symbol collection, not code mutation.
