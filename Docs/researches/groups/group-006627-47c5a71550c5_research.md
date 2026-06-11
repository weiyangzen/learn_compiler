## `sources/llvm-project/llvm/lib/Target/X86/X86MCInstLower.cpp`
- `Purpose:` central X86 asm-printer lowering layer from `MachineInstr` to `MCInst`, plus emission of multi-instruction pseudos and target-specific assembly-side fixups/comments.
- `Important symbols/config:` `X86MCInstLower` (`Lower`, `LowerMachineOperand`, `GetSymbolFromOperand`, `LowerSymbolOperand`), `NoAutoPaddingScope`, `emitNop`/`emitX86Nops`, `convertTailJumpOpcode`, `EnableBranchHint`, `BranchHintProbabilityThreshold`.
- `Dependencies:` tightly coupled to `X86AsmPrinter`, `MachineFunction`, `MCStreamer`, `MCCodeEmitter`, relocation/specifier enums in `X86II`/`X86`, stackmap/patchpoint/statepoint helpers, WinEH, ASan, CFGuard, XRay, TLS lowering, and constant-pool shuffle decoders.
- `Integration role:` `X86AsmPrinter::emitInstruction` is the dispatch hub. It routes normal instructions through `X86MCInstLower::Lower`, but handles many pseudos/custom sequences directly: TLS calls, stackmaps/patchpoints, patchable sleds, KCFI, ASan callbacks, SEH directives, Windows EH nop-after-call handling, and import-call-optimization markers.
- `Behavioral highlights:` symbol lowering encodes object-format- and relocation-specific expressions; late opcode rewriting handles tail jumps, `EH_RETURN`/`CLEANUPRET`/`CATCHRET`, `MULX*H*`, REP-prefixed BSF-as-TZCNT hints, and VEX/short-form encoding optimizations; verbose asm comments decode vector constants/shuffles for readability.
- `Risks:` this file is full of ABI-sensitive byte-layout logic. Subtle regressions can come from operand-count assumptions, relocation flag handling, code-model differences, Windows EH/IP2State nop placement, ICO-required nop preservation, and patchable/XRay sled byte counts.
- `Study notes:` read in this order: `emitInstruction` -> `X86MCInstLower::Lower` -> `LowerMachineOperand`/`LowerSymbolOperand` -> special emitters (`LowerTlsAddr`, `LowerPATCHPOINT`, `LowerPATCHABLE_*`) -> `maybeEmitNopAfterCallForWindowsEH`. The constant-comment helpers are non-semantic but useful for understanding vector instruction intent.

## `sources/llvm-project/llvm/lib/Target/X86/X86MachineFunctionInfo.cpp`
- `Purpose:` out-of-line implementation for X86 per-`MachineFunction` state, mainly YAML MIR support, cloning, and one stack-layout helper.
- `Important symbols/config:` `yaml::X86MachineFunctionInfo` ctor and `mappingImpl`, `X86MachineFunctionInfo::clone`, `initializeBaseYamlFields`, `setRestoreBasePointer`.
- `Dependencies:` `X86MachineFunctionInfo.h`, `X86RegisterInfo`, `MachineRegisterInfo`, `TargetSubtargetInfo`.
- `Integration role:` enables MIR serialization/deserialization of X86-specific fields and preserves them when cloning machine functions.
- `Behavioral highlights:` `setRestoreBasePointer(const MachineFunction*)` lazily computes a negative frame offset by scanning callee-saved regs and subtracting slot size for GPR32/GPR64 saves.
- `Risks:` `RestoreBasePointerOffset` is a `signed char`; large callee-saved areas could overflow if assumptions change. The helper also depends on callee-saved ordering and register-class membership.
- `Study notes:` pair this with the header to understand which fields actually round-trip through MIR; only `AMXProgModel` is visibly serialized here.

## `sources/llvm-project/llvm/lib/Target/X86/X86MachineFunctionInfo.h`
- `Purpose:` declaration of X86-specific per-machine-function state used across frame lowering, calling convention lowering, AMX handling, WinEH, red-zone/alloca tracking, and MIR YAML.
- `Important symbols/config:` `AMXProgModelEnum`, `yaml::X86MachineFunctionInfo`, and the main `X86MachineFunctionInfo` class with many getters/setters for frame indices, stack sizes, SEH state, AMX program model, push2/pop2 padding candidates, Swift async context, preallocated call metadata, and FP/BP clobber flags.
- `Dependencies:` LLVM CodeGen core types (`MachineFunctionInfo`, `Register`, `ForwardedRegister`, MIR YAML traits), STL `set`, optional storage.
- `Integration role:` shared state container consumed by multiple X86 passes and lowering stages; e.g. AMX pre-tile config checks `AMXProgModel`, `MOVPC32r` CFA adjustment code sets `HasCFIAdjustCfa`, frame lowering likely consumes many stack-related fields.
- `Behavioral highlights:` `getCalleeSavedFrameSize()` folds in `padForPush2Pop2`; `setAMXProgModel` forbids mixing models; preallocated-call bookkeeping assigns stable IDs and side arrays during isel.
- `Risks:` many fields have implicit lifecycle/phase assumptions and almost no invariants beyond asserts. Serialization is partial, so MIR-based workflows only preserve what mapping traits expose. `RestoreBasePointerOffset` being `signed char` is a tight representation choice.
- `Study notes:` separate fields into themes when reading: frame/return state, varargs, TLS/stack args, SEH/WinEH, AMX, Swift async, preallocated calls, and call-clobber annotations.

## `sources/llvm-project/llvm/lib/Target/X86/X86MacroFusion.cpp`
- `Purpose:` X86-specific scheduling mutation predicate for macro-fusing compare/test-style instructions with conditional branches.
- `Important symbols/config:` `classifyFirst`, `classifySecond`, `shouldScheduleAdjacent`, `createX86MacroFusionDAGMutation`.
- `Dependencies:` `X86BaseInfo` fusion classifiers, `X86Subtarget` feature queries, generic `MacroFusion`/`ScheduleDAGMutation` infrastructure.
- `Integration role:` plugs X86 fusion rules into the machine scheduler via `createMacroFusionDAGMutation(..., BranchOnly=true)`.
- `Behavioral highlights:` fusion is disabled unless the subtarget exposes `hasBranchFusion()` or `hasMacroFusion()`. Branch-fusion mode permits only `CMP`/`TEST` before any fuseable conditional jump; macro-fusion mode defers to `X86::isMacroFused`.
- `Risks:` behavior is feature-bit sensitive; a mismatch between opcode classification helpers and real hardware behavior will perturb scheduling and benchmarking rather than correctness.
- `Study notes:` this file is intentionally thin; most policy lives in `X86BaseInfo` classification tables and subtarget feature definitions.

## `sources/llvm-project/llvm/lib/Target/X86/X86MacroFusion.h`
- `Purpose:` public declaration for the X86 macro-fusion DAG mutation factory.
- `Important symbols/config:` `createX86MacroFusionDAGMutation()`.
- `Dependencies:` forward declaration of `ScheduleDAGMutation`, `<memory>`.
- `Integration role:` lets scheduler construction code opt into X86 fusion with a single mutation registration call.
- `Risks:` none in isolation; the header mainly documents that no effect occurs unless the target machine actually adds the mutation.
- `Study notes:` the comment points directly at the intended integration site: `X86TargetMachine::createMachineScheduler()`.

## `sources/llvm-project/llvm/lib/Target/X86/X86OptimizeLEAs.cpp`
- `Purpose:` machine-function pass that removes redundant `LEA`s and reuses existing `LEA` results for load/store address formation, primarily for code-size wins and some redundant-address cleanup.
- `Important symbols/config:` `DisableX86LEAOpt`, stats `NumSubstLEAs`/`NumRedundantLEAs`, `MemOpKey` and its `DenseMapInfo`, `X86OptimizeLEAsImpl` methods (`findLEAs`, `removeRedundantLEAs`, `removeRedundantAddrCalc`, `chooseBestLEA`, `replaceDebugValue`), legacy and new-PM pass wrappers.
- `Dependencies:` X86 addressing-operand layout (`X86::Addr*`, `X86II::getMemoryOperandNo`), `MachineRegisterInfo`, `MachineSizeOpts`, profile summary and block frequency info, debug info expression rewriting.
- `Integration role:` runs as an X86 machine pass; `removeRedundantLEAs` is always attempted within a block, while load/store address substitution only runs under `shouldOptimizeForSize`.
- `Behavioral highlights:` keys memory operands by base/scale/index/segment plus “similar” displacement identity; can hoist a later `LEA` above a user in the same block; updates debug-value instructions to preserve address offsets when replacing a `LEA` result register.
- `Risks:` block-local only, so profitability is conservative. Correctness depends on operand-shape assumptions, 32-bit displacement fitting, register-class compatibility, and safe motion of post-dominating `LEA`s. Debug-info rewriting is delicate and easy to regress.
- `Study notes:` read `MemOpKey`/`isSimilarDispOp` first, then `isReplaceable` and `chooseBestLEA`; those define almost all legality/profitability rules.

## `sources/llvm-project/llvm/lib/Target/X86/X86PadShortFunction.cpp`
- `Purpose:` Atom-oriented machine pass that pads short return paths with `NOOP`s to avoid a return-address-readiness stall on some Intel Atom-family CPUs.
- `Important symbols/config:` `PadShortFunc`, `VisitedBBInfo`, `Threshold = 4`, `findReturns`, `cyclesUntilReturn`, `addPadding`, statistic `NumBBsPadded`.
- `Dependencies:` `X86Subtarget::padShortFunctions()`, `TargetSchedModel` latency/issue-width queries, size-optimization heuristics via PSI/MBFI.
- `Integration role:` scans from function entry, finds basic blocks whose path-to-return latency is below threshold, and inserts enough `NOOP`s immediately before the `RET`.
- `Behavioral highlights:` skips `optsize` functions and per-BB size-sensitive regions; caches per-BB cycle counts; multiplies padding by scheduler `IssueWidth`, so “cycles to add” becomes multiple `NOOP` instructions.
- `Risks:` path exploration is heuristic and entry-rooted; cached cycle summaries ignore path-sensitive nuances beyond first computation. Latency model quality directly affects padding decisions, and only physical-register (`NoVRegs`) machine functions are supported.
- `Study notes:` the pass is microarchitecture-specific and performance-only; useful to compare with `X86PfmCounters.td` and Atom subtarget feature gating for broader tuning context.

## `sources/llvm-project/llvm/lib/Target/X86/X86PartialReduction.cpp`
- `Purpose:` IR-level X86 transform that recognizes horizontal reduction patterns and rewrites profitable leaves into forms SelectionDAG can lower to `pmaddwd`/related idioms or `psadbw` intrinsics.
- `Important symbols/config:` `X86PartialReduction`, `tryMAddReplacement`, `trySADReplacement`, `matchAddReduction`, `collectLeaves`, `matchVPDPBUSDPattern`, legacy and new-PM pass wrappers.
- `Dependencies:` X86 target machine/subtarget feature checks (`SSE2`, `SSE4.1`, `AVX2`, `AVX512BW`, `VNNI`), IR pattern matching, `KnownBits`/sign-bit analysis, X86 intrinsics declarations.
- `Integration role:` runs on LLVM IR after target selection decisions become relevant; transforms vector arithmetic trees so later lowering can use narrower or specialized SIMD instructions.
- `Behavioral highlights:` detects reduction pyramids ending in `extractelement 0`; avoids interfering with in-BB VNNI opportunities; can collapse abs-difference-on-zext-i8 patterns to `psadbw` intrinsics with lane splitting/recombination.
- `Risks:` pattern matching is strict and use-count sensitive; rewrites depend on target feature availability and may trade one canonical form for another that later passes must still optimize well. Cross-BB reasoning is limited to specific add/phi shapes.
- `Study notes:` start with `matchAddReduction`, then `collectLeaves`; those determine the search space before the two replacement routines apply.

## `sources/llvm-project/llvm/lib/Target/X86/X86PassRegistry.def`
- `Purpose:` X86 backend pass registry list for the new pass builder / registration plumbing, using macro re-inclusion instead of a normal header.
- `Important symbols/config:` macro groups `MODULE_PASS`, `FUNCTION_PASS`, `MACHINE_FUNCTION_PASS`, `DUMMY_MACHINE_FUNCTION_PASS`; entries include `x86-partial-reduction`, `x86-optimize-leas`, `x86-pre-tile-config`, and many others.
- `Dependencies:` consumers define the macros before including this file; no include guard by design.
- `Integration role:` central enumeration point mapping textual pipeline names to pass constructors. It is how X86-specific passes become available to pipeline parsing and pass registration infrastructure.
- `Risks:` ordering and naming are API-like: renaming strings or constructors affects pass pipeline compatibility. “Dummy” entries indicate named hooks without regular constructor wiring in this file.
- `Study notes:` use this as the index for backend pass coverage and to confirm whether a pass has function-level, machine-function-level, or module-level registration.

## `sources/llvm-project/llvm/lib/Target/X86/X86PfmCounters.td`
- `Purpose:` TableGen description of hardware performance-counter presets for many X86 CPUs, including default cycle/uop counters, issue-port groupings, and validation counters.
- `Important symbols/config:` reusable counters like `UnhaltedCoreCyclesPfmCounter`, `UopsIssuedPfmCounter`; default validation counter lists for Intel/AMD; many `ProcPfmCounters` definitions and `PfmCountersBinding<cpu, ...>` associations.
- `Dependencies:` TableGen classes such as `PfmCounter`, `ProcPfmCounters`, `PfmIssueCounter`, `PfmValidationCounter`, `PfmCountersBinding`.
- `Integration role:` provides microarchitecture-specific perf-counter metadata for tooling or analysis layers that need standardized counter names by CPU string.
- `Behavioral highlights:` Intel definitions often add port-level issue counters and validation events; AMD definitions vary by family; there is an explicit empty X86 default, so bindings are opt-in by CPU model.
- `Risks:` string names encode external perf-event syntax and are fragile against libpfm/perf naming differences. Coverage is selective; unsupported or renamed CPU strings fall back to no default counters.
- `Study notes:` the file is best read as data, not logic. Compare per-family issue-counter names to infer how LLVM groups execution resources for performance validation.

## `sources/llvm-project/llvm/lib/Target/X86/X86PreTileConfig.cpp`
- `Purpose:` machine-function pass that inserts `ldtilecfg` setup points for AMX tile-register usage under the managed-register-allocation programming model.
- `Important symbols/config:` `MIRef`, `BBInfo`, `X86PreTileConfigImpl`, `collectShapeInfo`, `hoistShapesInBB`, `isDestructiveCall`, `isAMXInstruction`, `emitErrorMsg`.
- `Dependencies:` `X86MachineFunctionInfo` (`AMXProgModel` gate), tile register classes/opcodes, `MachineLoopInfo`, `MachineRegisterInfo`, stack-frame object creation, SIMD zeroing instructions used to initialize the tile-config memory block.
- `Integration role:` analyzes AMX pseudo instructions and their shape operands, places `PLDTILECFGV` after dominating shape definitions and after destructive calls that clobber AMX state, and materializes the stack-resident tile-config payload in the entry block.
- `Behavioral highlights:` only runs for `ManagedRA`; tracks “need tile config live-in” through CFG predecessors/successors, treats loop backedges specially, may hoist shape defs within a block if safe, and emits a hard compile error if shape reachability conditions cannot be satisfied.
- `Risks:` legality depends on detailed CFG/dataflow assumptions and limited hoisting support. Cross-BB shape hoisting is explicitly not implemented, so valid-but-complex patterns may fail with an error. Call-clobber reasoning relies on regmask inspection.
- `Study notes:` read the pass in three phases: AMX/shape discovery, config-point propagation, then physical insertion plus stack-object initialization. Pair with `X86MachineFunctionInfo` for the AMX program-model contract.

## `sources/llvm-project/llvm/lib/Target/X86/X86RegisterBanks.td`
- `Purpose:` TableGen declaration of GlobalISel-style register banks for X86.
- `Important symbols/config:` `GPRRegBank` for `[GR64]`, `VECRRegBank` for `[VR512]`, `PSRRegBank` for pseudo FP banks `[RFP32, RFP64, RFP80]`.
- `Dependencies:` `RegisterBank` TableGen class and register classes defined elsewhere.
- `Integration role:` supplies the coarse bank partitioning used by register-bank selection and related GlobalISel infrastructure.
- `Risks:` intentionally minimal; bank coverage is broad rather than fine-grained, so later mapping logic elsewhere must refine subregister/class details. Missing banks here would block bank selection for affected classes.
- `Study notes:` this file is declarative scaffolding. The notable design choice is that vector state is represented as one `VECR` bank rooted at `VR512`, implying smaller vector classes are expected to map through that hierarchy.
