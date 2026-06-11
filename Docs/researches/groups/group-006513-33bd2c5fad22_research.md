## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonLiveVariables.h`
- Purpose: declares a Hexagon-specific `MachineFunctionPass` for liveness computation and incremental/local liveness maintenance at MIR level, including MBB renumbering and distance tracking.
- Important symbols: `UseDef_t`, `MBBUseDef_t`, `MIUseDef_t`, interval aliases, `HexagonLiveVariables`, `HLVComplete`, `recalculate`, `updateLocalLiveness`, `incrementalUpdate`, `constructUseDef`, `isLiveOut`, `isUsedWithin`, `isDefinedWithin`, `regenerateDistanceMap`.
- Dependencies: Hexagon target headers plus generic LLVM CodeGen MIR classes; implementation is hidden behind `std::unique_ptr<HexagonLiveVariablesImpl>`.
- Integration role: reusable backend analysis/state holder for later Hexagon MIR transforms that need accurate kill/use/def/live-out data or layout distances.
- Risks: API comments explicitly call `incrementalUpdate` “extremely fragile”; correctness depends on operand use/def flags already being accurate; interface suggests partial local updates can diverge from global truth if misused.
- Study notes: inspect the `.cpp` for how `MBBUseDef_t`/`MIUseDef_t` are populated, what `HLVComplete` actually guarantees, and how distance maps are consumed by scheduling/packetization-like passes.

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonLoadStoreWidening.cpp`
- Purpose: combines adjacent narrow Hexagon memory ops into fewer wide loads/stores to reduce store queue pressure, packet count, and cycles.
- Important symbols/config: `HexagonLoadStoreWidening` helper with `WideningMode {Store, Load}`, `MaxWideSize = 8`, `ProcessedInsts`, CLI knob `max-bb-size-for-load-store-widening`; public passes `HexagonStoreWidening` and `HexagonLoadWidening`.
- Core mechanics: `handledInstType` filters supported opcodes; `createGroups`/`createGroup` build reorderable same-base groups; `areAdjacent` and `selectInsts` enforce adjacency/alignment/power-of-two-size rules; `createWideStores`/`createWideLoads` synthesize replacement MIR; `replaceInsts` inserts new code at load/store-specific positions.
- Dependencies: `AliasAnalysis`, `MachineMemOperand`, Hexagon opcode helpers, register classes, `BuildMI`, and post-inc/addasl-specific addressing knowledge.
- Integration role: late MIR peephole/combining pass that preserves AA and operates per basic block independently.
- Risks: many target-specific assumptions are hard-coded, especially around post-increment, addasl forms, alignment, imm ranges, and group reorderability; load widening is intentionally limited to 32-bit loads; mis-modeled aliasing or kill flags could silently change semantics.
- Study notes: verify how `widenLoadStoreAddAsl` interacts with copy chains and subregister classes, and how new memoperands/kill flags are preserved after widening.

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonLoopAlign.cpp`
- Purpose: sets 32-byte preferred alignment on small, profitable single-basic-block loops.
- Important symbols/config: hidden CLI knobs `disable-hexagon-loop-align`, `hexagon-hvx-loop-align-limit-ub`, `hexagon-tiny-loop-align-limit-ub`, `hexagon-loop-align-limit-ub/lb`, bundle limits, and `hexagon-loop-edge-threshold`.
- Core logic: `isSingleLoop` requires a self-successor and exactly two successors; `shouldBalignLoop` counts non-debug instructions, bundles, and HVX presence until `endloop`; `attemptToBalignSmallLoop` uses `MBFI * MBPI` back-edge frequency to decide profitability, then calls `MBB.setAlignment(Align(32))`.
- Dependencies: `MachineBranchProbabilityInfo`, `MachineBlockFrequencyInfo`, `HexagonSubtarget`, `TargetMachine` opt level.
- Integration role: target micro-optimization gated by subtarget (`tiny core`, HVX) and codegen optimization level.
- Risks: only handles simple self-loop shape; count stops at `endloop`; alignment decision is heuristic-heavy and CLI-tunable, so profitability can shift by workload or packetizer behavior.
- Study notes: check pipeline placement relative to block layout/branch relaxation, since later code motion could reduce the value of the alignment hint.

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonLoopIdiomRecognition.cpp`
- Purpose: Hexagon-specific loop idiom recognizer for two families: memcpy/memmove-like strided copy loops and polynomial-multiply idioms that can become `llvm.hexagon.M4.pmpyw`.
- Important symbols/config: many hidden knobs such as `disable-memcpy-idiom`, `disable-memmove-idiom`, runtime/compile-time thresholds, `only-nonnested-memmove-idiom`, `disable-hexagon-volatile-memcpy`, and `hlir-simplify-limit`.
- Structure: `HexagonLoopIdiomRecognize` is the main engine; `HexagonLoopIdiomRecognizeLegacyPass` wraps the legacy PM; `HexagonLoopIdiomRecognitionPass::run` is the new PM entry. The large nested `Simplifier` clones instruction trees and applies local rewrite rules to normalize select/bitop/shift idioms before matching.
- Polynomial multiply path: `PolynomialMultiplyRecognize` detects left- or right-shift select/xor recurrence forms, optionally promotes types to 32-bit, can convert right-shift loops into left-shift equivalents, computes inverse polynomials with `getInverseMxN`, and emits `hexagon_M4_pmpyw` intrinsic calls.
- Memcpy/memmove path: `isLegalStore`, `collectStores`, `processCopyingStore`, `mayLoopAccessLocation`, and `coverLoop` analyze simple strided load-store loops with SCEV, AA, dominance, TLI, and preheader insertion; runtime overlap checks can split preheaders and build conditional memmove/volatile runtime calls.
- Dependencies: AA, LoopInfo, ScalarEvolution, DominatorTree, TargetLibraryInfo, PatternMatch, IRBuilder, intrinsics/runtime libcalls, and loop canonicalization (`LoopSimplify`, `LCSSA`).
- Integration role: target-aware IR loop canonicalization/strength reduction pass that substitutes backend-favorable intrinsics or library calls before instruction selection.
- Risks: transformation legality relies on subtle SCEV/AA/dominance facts; `recognize()` comments admit pre-scan may mutate loops before full proof; right-shift canonicalization/promotion is intricate; memmove runtime block surgery updates dominators manually and is fragile if CFG invariants change.
- Study notes: this file is the densest in the group; trace one path at a time: `recognize()` for pmpy, then `processCopyingStore()` for memcpy/memmove. The simplifier rules are essential to understanding why pattern matching succeeds.

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonLoopIdiomRecognition.h`
- Purpose: declares the new-pass-manager loop pass wrapper `HexagonLoopIdiomRecognitionPass`.
- Important symbols: `OptionalPassInfoMixin<HexagonLoopIdiomRecognitionPass>`, `run(Loop&, LoopAnalysisManager&, LoopStandardAnalysisResults&, LPMUpdater&)`.
- Dependencies: `PassManager.h` and `LoopPassManager.h`.
- Integration role: provides the NPM entry point matching the legacy implementation in the `.cpp`.
- Risks: header is intentionally thin; all semantics live in the implementation.
- Study notes: use this as the API surface only; all interesting behavior is in `HexagonLoopIdiomRecognition.cpp`.

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonMCInstLower.cpp`
- Purpose: lowers `MachineInstr` operands and special Hexagon pseudo-instructions into `MCInst` form for asm/object emission.
- Important symbols: `GetSymbolRef`, `HexagonLowerToMC`, `HexagonMCExpr::VariantKind`, `HexagonMCInstrInfo::setMustExtend`, `extendIfNeeded`.
- Core logic: special-cases loop markers (`ENDLOOP0/1`) and patchable entry/exit/tail/event pseudos; otherwise builds a child `MCInst`, converts each `MachineOperand` kind into `MCOperand`, wraps immediates/symbol refs in `HexagonMCExpr`, then post-processes via `HexagonAsmPrinter::HexagonProcessInstruction` and const-extension logic.
- Dependencies: `HexagonAsmPrinter`, target MC expr/instr helpers, `MCSymbolRefExpr`, `MCBinaryExpr`, `MCConstantExpr`, machine operand target flags such as `MO_PCREL`, `MO_GOT`, `MO_LO16`, `HMOTF_ConstExtended`.
- Integration role: last-stage bridge from MIR to MC layer, including ABI/relocation-sensitive lowering.
- Risks: target flags directly control relocation variant; bad operand flags or missing operand kinds cause `llvm_unreachable`; FP immediates are bitcast and treated like integer constants, which is correct only because callers use them in GPR-setting contexts.
- Study notes: pay attention to the nested-inst packaging: lowered instruction is appended as `MCOperand::createInst(MCI)` to `MCB`, not emitted standalone.

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonMachineFunctionInfo.cpp`
- Purpose: out-of-line support for `HexagonMachineFunctionInfo`, especially cloning and MIR YAML serialization helpers.
- Important symbols: `anchor()`, `clone`, `regToString`, `yaml::HexagonFunctionInfo` ctor, `mappingImpl`, `initializeBaseYamlFields`.
- Dependencies: `MachineRegisterInfo`, `TargetRegisterInfo`, YAML MIR mapping utilities, `printReg`.
- Integration role: preserves Hexagon per-function metadata across cloning and MIR textual serialization.
- Risks: YAML support currently only serializes `StackAlignBaseReg`; `initializeBaseYamlFields` is empty, so deserialization support appears minimal in the visible subset.
- Study notes: pair with the header to see all stored fields versus the very small subset exposed through YAML.

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonMachineFunctionInfo.h`
- Purpose: declares Hexagon target-specific `MachineFunctionInfo` state plus YAML serialization structure.
- Important symbols: packet flags `Hexagon::StartPacket` / `EndPacket`; fields for `SRetReturnReg`, `StackAlignBaseReg`, varargs frame indices, `HasClobberLR`, `HasEHReturn`, and `PacketInfo`; accessors/mutators; nested `yaml::HexagonFunctionInfo`.
- Dependencies: `MIRYamlMapping.h`, `MachineFunction.h`, STL `std::map`.
- Integration role: shared target state for ABI lowering, stack/frame handling, packet boundary bookkeeping, and MIR I/O.
- Risks: several integer frame-index members are default-uninitialized in the visible declaration; correctness therefore depends on every user setting them before read. `PacketInfo` keys raw `MachineInstr*`, so stale entries are possible if users do not manage instruction lifetime carefully.
- Study notes: packet boundary tags likely interact with packetizer/scheduler/emitter stages; search for `isStartPacket`/`isEndPacket` users when tracing bundling semantics.

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonMachineScheduler.cpp`
- Purpose: customizes LLVM’s VLIW machine scheduler resource model and candidate scoring for Hexagon.
- Important symbols: `HexagonVLIWResourceModel::hasDependence`, `HexagonConvergingVLIWScheduler::createVLIWResourceModel`, `SchedulingCost`.
- Core logic: suppresses dependence edges for `.cur` load formation and any pair `canExecuteInBundle`; boosts scheduling cost for `.cur`-eligible loads when resource-available from the active top/bottom queue.
- Dependencies: generic `MachineScheduler`, `VLIWMachineScheduler`, Hexagon `InstrInfo`/`Subtarget`.
- Integration role: target scheduler hook that encourages bundle formation and specific load pairing without rewriting MIR itself.
- Risks: relaxing dependence edges is only safe if `mayBeCurLoad`/`canExecuteInBundle` are exact; overly permissive answers could allow illegal bundle shapes or hazard violations.
- Study notes: behavior is tiny but high leverage; to understand actual effect, inspect where this scheduler is installed and how `PriorityTwo` compares to base heuristics.

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonMachineScheduler.h`
- Purpose: declares the Hexagon-specific VLIW resource model and scheduler subclasses.
- Important symbols: `HexagonVLIWResourceModel`, `HexagonConvergingVLIWScheduler`, overridden `hasDependence`, `createVLIWResourceModel`, `SchedulingCost`.
- Dependencies: `MachineScheduler.h`, `RegisterPressure.h`, `TargetSubtargetInfo.h`, `VLIWMachineScheduler.h`.
- Integration role: API surface for plugging Hexagon scheduling policy into LLVM’s machine scheduler.
- Risks: header contains no state of its own; contract correctness depends on base scheduler invariants.
- Study notes: read alongside the `.cpp`; the interface is intentionally minimal.

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonMask.cpp`
- Purpose: size optimization pass that replaces certain constant-extended `A2_tfrsi` immediates with `S2_mask` on v66+.
- Important symbols/config: `HexagonMask` pass, `replaceConstExtTransferImmWithMask`, `isShiftedMask_32`, and checks for `OptSize` plus `hasV66Ops`.
- Core logic: scans MIR for `A2_tfrsi` with large immediates, detects shifted-mask constants whose index/length fit 5 bits, inserts `S2_mask Len,Idx`, and erases the old transfer.
- Dependencies: Hexagon subtarget/instr info, `MathExtras`, MIR builders.
- Integration role: late code-size peephole gated strictly for `-Os`-like functions and ISA support.
- Risks: only triggers for a narrow immediate shape; pass returns `true` whenever eligible function/subtarget is processed even if no replacement occurs, which may over-report change to the pass manager.
- Study notes: `S2_mask` semantics are relied on for exact constant reproduction; verify downstream assembler/disassembler support if extending this.

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonNewValueJump.cpp`
- Purpose: post-RA pass that fuses feeder + compare + predicated branch into Hexagon “new value jump” instructions.
- Important symbols/config: statistics `NumNVJGenerated`; knobs `nvj-count`, `disable-nvjump`; helpers `canBeFeederToNewValueJump`, `commonChecksToProhibitNewValueJump`, `canCompareBeNewValueJump`, `getNewValueJumpOpcode`, `isNewValueJumpCandidate`.
- Core logic: walks each MBB bottom-up, finds eligible jump, then defining compare for the predicate, then a movable feeder for one compare operand; validates hazards, kill/use interference, store/call/barrier exclusions, packetizer availability, and branch bias, then splices feeder/compare before jump and replaces them with a chosen `J4_*jumpnv_*` opcode.
- Dependencies: `MachineBranchProbabilityInfo`, Hexagon subtarget/register/instr info, post-RA physical-register reasoning, packetizer enable flag.
- Integration role: backend-specific branch peephole contingent on packetization and new-value hardware support.
- Risks: many ad hoc movement checks compensate for absent global physreg liveness; comments note this should ideally run earlier but cannot because of spills; pass unconditionally returns `true` after processing, even if no NVJ was formed.
- Study notes: the opcode-selection table in `getNewValueJumpOpcode` is the semantic core; confirm compare polarity, operand swapping, and branch-probability-based taken/non-taken variant selection.

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonOperands.td`
- Purpose: TableGen operand and immediate predicate definitions for Hexagon asm parsing/selection.
- Important symbols: `f32Imm`, `f64Imm`, `s8_0Imm64Pred`, `s9_0Imm`, `s27_2Imm` with `addSignedImmOperands`, `r32_0ImmPred`, `u9_0ImmPred`, `u64_0Imm`, `n1Const`/`sgp10Const` with custom decoders, and `bblabel`/`bbl`.
- Dependencies: TableGen operand classes, parser match classes, decoder methods, `PatLeaf` predicates using helper predicates like `isInt`/`isUInt`.
- Integration role: shared declarative operand vocabulary for asm parser, decoder, and instruction patterns.
- Risks: semantics of decoder/render methods are elsewhere; immediate predicates here are only as correct as the corresponding backend consumers and instruction encodings.
- Study notes: this file is small but central for mapping textual/SelectionDAG immediates onto Hexagon-specific operand classes.

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonOptAddrMode.cpp`
- Purpose: MIR/RDF-based pass that rewrites address computations into richer Hexagon addressing modes to remove `addi`, global transfers, or `addasl` scaffolding.
- Important symbols/config: knob `hexagon-amode-growth-limit`; dependency on external `RDFFuncBlockLimit`; class state around `DataFlowGraph`, `Liveness`, `ProcessedAddiInsts`, `Deleted`; main helpers `processAddBases`, `processAddUses`, `analyzeUses`, `changeLoad`, `changeStore`, `changeAddAsl`, `isValidOffset`.
- Core mechanics: builds RDF graph and liveness, collects real uses of defs, validates single reaching defs, rewrites `A2_addi` users by folding immediates into load/store offsets, can retarget sibling `addi` instructions to a first base to enable later folding, and can transform `tfrsi`/`addasl`-based global addressing into absolute or base+register-offset forms when all uses support it.
- Dependencies: Hexagon addressing-mode conversion helpers (`changeAddrMode_*`), RDF/liveness framework, dominator tree/frontier, register aliasing, MIR builders.
- Integration role: late backend cleanup that exploits exact post-isel addressing capabilities using dataflow instead of local pattern matching.
- Risks: complexity is high and strongly tied to RDF correctness; it mutates uses and then patches reaching defs locally to avoid rebuilds until the end; many bailouts are conservative around phis, predication, live-ins, HVX offsets, and frame indices.
- Study notes: follow `runOnMachineFunction -> processBlock`; the pass has two distinct transformations: `addi` offset folding and `tfrsi/addasl` absolute-address folding.

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonOptimizeSZextends.cpp`
- Purpose: IR pass removing redundant sign-extension work for Hexagon ABI-promoted arguments and for certain already-sign-extended intrinsics.
- Important symbols: `HexagonOptimizeSZextends`, `intrinsicAlreadySextended`, explicit support for `llvm.hexagon.A2.addh.l16.sat.ll`.
- Core logic: for `sext`-annotated non-pointer arguments, replaces direct `SExtInst` users with a freshly inserted entry-block sext from the original argument; separately recognizes `shl 16` followed by `ashr 16` around selected intrinsics and rewrites uses back to the intrinsic result.
- Dependencies: IR `Function`, `Instructions`, `IntrinsicInst`, `StackProtector`, Hexagon intrinsics.
- Integration role: target ABI clean-up before backend lowering, reducing redundant scalar IR around argument and intrinsic handling.
- Risks: comment itself is uncertain about ABI wording; the arg rewrite only touches direct `SExtInst` uses, not broader extend patterns; second transform handles a very narrow intrinsic/opcode shape and does not erase the now-dead shift pair.
- Study notes: check calling-convention lowering to confirm the ABI assumption; the pass is intentionally narrow and legacy-PM only in the visible code.

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonPassRegistry.def`
- Purpose: registry fragment enumerating Hexagon loop passes for macro-based pass registration.
- Important symbols: `LOOP_PASS("hexagon-loop-idiom", HexagonLoopIdiomRecognitionPass())` and `LOOP_PASS("hexagon-vlcr", HexagonVectorLoopCarriedReusePass())`.
- Dependencies: macro contract from includer; no include guard by design.
- Integration role: wires pass names to constructors in the backend’s pass registration machinery.
- Risks: only loop-pass entries are visible here; ordering and inclusion context are external, so this file alone does not show where passes run.
- Study notes: useful as a top-level index for new-pass-manager Hexagon loop passes; follow the constructor names into implementation files.
