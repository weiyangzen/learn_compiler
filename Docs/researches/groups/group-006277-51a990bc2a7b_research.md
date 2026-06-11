## `sources/llvm-project/llvm/lib/CodeGen/EarlyIfConversion.cpp`
- Purpose: implements SSA-form machine-level early if-conversion, turning branch diamonds/triangles into speculative execution plus `select`, or predicated instruction sequences in the separate predicator pass.
- Important symbols/config: `SSAIfConv` owns CFG shape detection and rewrite; `PHIInfo` caches tail-phi/select latency data; CLI knobs `early-ifcvt-limit`, `stress-early-ifcvt`, `enable-early-ifcvt-data-dependent`, `early-ifcvt-max-steps`; statistics track seen/converted diamonds/triangles and branch predictability cases.
- Dependencies: heavily uses `TargetInstrInfo`/`TargetRegisterInfo`/`MachineRegisterInfo`, `MachineDominatorTree`, `MachineLoopInfo`, `MachineTraceMetrics`, `MachineBranchProbabilityInfo`, and `MachineOptimizationRemarkEmitter`; target hooks like `analyzeBranch`, `canInsertSelect`, `insertSelect`, `isPredicable`, `PredicateInstruction`, `isProfitableToIfCvt` drive legality/profitability.
- Integration role: `EarlyIfConverter` runs on post-order dominator traversal, repeatedly converts eligible heads and updates dom tree/loop info/trace metrics; `EarlyIfConverterPass` is the new-PM wrapper, `EarlyIfConverterLegacy` the legacy pass; `EarlyIfPredicator` is a distinct legacy pass using predication instead of speculation.
- Risks: legality is conservative around loads, regmasks, live-in physregs, and insertion-point clobbers; data-dependent branch handling only walks a bounded def-use chain in the head block and ignores cases across calls/blocks; CFG/PHI correctness depends on careful Tail/TBB/FBB rewriting and kill-flag cleanup.
- Study notes: follow `canConvertIf()` for shape recognition, `findInsertionPoint()` for physreg safety, `replacePHIInstrs()`/`rewritePHIOperands()` for SSA repair, and `shouldConvertIf()` for the trace/critical-path cost model.

## `sources/llvm-project/llvm/lib/CodeGen/EdgeBundles.cpp`
- Purpose: computes the `EdgeBundles` CFG-edge equivalence classes used by later codegen analyses/visualization.
- Important symbols/config: `EdgeBundles::init()` builds union-find classes over “incoming” and “outgoing” edge nodes per block; `ViewEdgeBundles` enables Graphviz visualization; `Blocks` stores reverse bundle-to-block mapping.
- Dependencies: relies on `MachineFunction`, `MachineBasicBlock` successor iteration, LLVM pass registration, and `GraphWriter` specialization via `WriteGraph<>`.
- Integration role: exposed through both `EdgeBundlesAnalysis` (new PM) and `EdgeBundlesWrapperLegacy`; invalidation is tied to CFG preservation.
- Risks: bundle numbering assumes stable `MachineBasicBlock::getNumber()`/`getNumBlockIDs()`; analysis becomes stale after CFG edits unless preserved correctly.
- Study notes: the model is bipartite-like: each block contributes two endpoints (`2*n` incoming, `2*n+1` outgoing), and joins propagate along CFG edges.

## `sources/llvm-project/llvm/lib/CodeGen/ExecutionDomainFix.cpp`
- Purpose: fixes execution-domain mismatches for a target register class by tracking live physregs through blocks and collapsing ambiguous domain choices when necessary.
- Important symbols/config: `DomainValue` chains represent possible domains plus attached instructions; core methods are `force`, `collapse`, `merge`, `visitHardInstr`, `visitSoftInstr`, and `processBasicBlock`; `AliasMap` maps physreg aliases into tracked register-class indices.
- Dependencies: depends on target hooks `getExecutionDomain`/`setExecutionDomain`, `ReachingDefInfo`, `LoopTraversal`, `MachineRegisterInfo`, and target register alias iteration.
- Integration role: machine pass over one register class (`RC` comes from the pass instance/header), traversing blocks in loop-aware order, propagating domain state through `MBBOutRegsInfos`.
- Risks: correctness hinges on refcounted `DomainValue` lifecycle and chain resolution; only relevant physregs in `RC` are tracked; merging/collapsing can introduce extra domain crossings when compatibility is lost.
- Study notes: understand the distinction between “hard” instructions with fixed domain versus “soft” instructions with a domain bitmask, then trace how `visitSoftInstr()` chooses/merges domains and attaches pending instructions for later collapse.

## `sources/llvm-project/llvm/lib/CodeGen/ExpandIRInsts.cpp`
- Purpose: IR-level legalization/expansion pass for large-width fp/int conversions, `frem`, and oversized div/rem operations when targets cannot lower them directly.
- Important symbols/config: CLI knobs `expand-fp-convert-bits` and `expand-div-rem-bits`; helpers `expandPow2DivRem`, `expandFPToI`, `expandIToFP`, `scalarize`; `FRemExpander` builds exact or approximate `frem` sequences, including loop-based remainder computation.
- Dependencies: uses `TargetLowering` legality queries, `LibcallLoweringInfo`, `IntegerDivision` helpers, `AssumptionCache`, `SimplifyQuery`, `IRBuilder`, and module/function pass plumbing for both PMs.
- Integration role: `runImpl()` scans instructions, scalarizes fixed vectors if needed, and expands worklist items late in IR before codegen; new-PM pass requires `LibcallLoweringModuleAnalysis`, legacy pass requires `LibcallLoweringInfoWrapper`.
- Risks: scalable vectors are explicitly unsupported; many expansions synthesize CFG and depend on poison/undef handling via `freeze`; comments note incomplete vector power-of-two handling and some fp16/bfloat16/x86_fp80 workarounds.
- Study notes: the pass mixes three styles of lowering: direct algebraic rewrites (`expandPow2DivRem`), compiler-rt-like control-flow synthesis (`expandFPToI`/`expandIToFP`), and intrinsic-driven math expansion (`FRemExpander`).

## `sources/llvm-project/llvm/lib/CodeGen/ExpandPostRAPseudos.cpp`
- Purpose: expands post-register-allocation pseudo instructions, mainly `COPY` and `SUBREG_TO_REG`, into concrete machine operations.
- Important symbols/config: `ExpandPostRA::run()` walks pseudos; `LowerSubregToReg()` lowers `SUBREG_TO_REG`, possibly replacing dead/identity cases with `KILL`; target hook `expandPostRAPseudo` gets first chance.
- Dependencies: `TargetInstrInfo::lowerCopy`, `copyPhysReg`, `TargetRegisterInfo::getSubReg`, machine CFG/loop/dom analyses only for preservation declarations.
- Integration role: late machine pass after register allocation, preserving CFG, loops, and dominators.
- Risks: assumes physical-register operands for `SUBREG_TO_REG`; unreachable on `INSERT_SUBREG`/`EXTRACT_SUBREG` means earlier passes must have removed them.
- Study notes: the subtle part is adding an implicit def of the full destination register after the physical subregister copy so later uses see the enclosing register live.

## `sources/llvm-project/llvm/lib/CodeGen/ExpandReductions.cpp`
- Purpose: lowers vector reduction intrinsics to shuffle trees or explicit loops, letting targets defer reduction legalization until just before codegen.
- Important symbols/config: `expandReductions()` collects eligible `IntrinsicInst`s; uses `getArithmeticReductionInstruction`, `getMinMaxReductionRecurKind`, `getShuffleReduction`, `expandReductionViaLoop`, and ordered-reduction helpers.
- Dependencies: target choice comes from `TargetTransformInfo::shouldExpandReduction` and preferred shuffle style; optional `DominatorTree`/`LoopInfo` are used for scalable-vector loop expansion.
- Integration role: function pass under both PMs; preserves DT/LI analyses after rewriting.
- Risks: fixed-vector shuffle lowering is skipped for non-power-of-two lane counts; floating max/min shuffle expansion requires `nnan`; ordered floating add/mul only handled when FMF disallow reassociation.
- Study notes: reduction handling splits into three regimes: fixed-vector shuffle, scalable-vector loop, and special i1 logical-and/or canonicalization via bitcast-and-compare.

## `sources/llvm-project/llvm/lib/CodeGen/ExpandVectorPredication.cpp`
- Purpose: expands `llvm.vp.*` intrinsics according to target legalization strategy, either discarding/folding EVL, or converting VP ops into ordinary/masked IR.
- Important symbols/config: `CachingVPExpander` is the core state object; CLI overrides `expandvp-override-evl-transform` and `expandvp-override-mask-transform` force strategies for testing; stats `NumFoldedVL` and `NumLoweredVPOps` count transformations.
- Dependencies: driven by `TargetTransformInfo::getVPLegalizationStrategy`; uses `VPIntrinsic` APIs, reduction identity helpers, `get_active_lane_mask`, masked load/store/gather/scatter builders, and speculation checks.
- Integration role: library-style helper `expandVectorPredicationIntrinsic()` performs per-intrinsic legalization; not a whole-pass file here.
- Risks: `sanitizeStrategy()` is crucial because non-speculatable ops cannot simply drop EVL; conversion support is selective by intrinsic kind, so unsupported VP ops remain unchanged if no lowering path matches.
- Study notes: distinguish two orthogonal transformations: EVL handling (`Legal`/`Discard`/`Convert` into mask) and op handling (`Legal`/`Convert` to non-VP). Memory ops generally become masked ops; arithmetic/comparisons often become ordinary instructions after safe-lane handling.

## `sources/llvm-project/llvm/lib/CodeGen/FEntryInserter.cpp`
- Purpose: inserts a `TargetOpcode::FENTRY_CALL` pseudo at function entry when the IR function carries `fentry-call="true"`.
- Important symbols/config: `FEntryInserter::run()` reads the string attribute and inserts into the first machine basic block at `begin()`.
- Dependencies: `MachineFunction`, `TargetInstrInfo`, `BuildMI`, and both machine pass manager styles.
- Integration role: tiny machine pass for patchable prologue instrumentation.
- Risks: behavior is all-or-nothing on a string attribute check; assumes target later lowers `FENTRY_CALL`.
- Study notes: minimal pass; the interesting part is that instrumentation is represented as a machine pseudo, not emitted directly.

## `sources/llvm-project/llvm/lib/CodeGen/FaultMaps.cpp`
- Purpose: records faulting operations and serializes per-function fault map metadata into a dedicated object-file section.
- Important symbols/config: `FaultMaps::recordFaultingOp()` stores function-relative faulting/handler offsets; `serializeToFaultMapSection()` writes section header and per-function tables; version constant is `1`.
- Dependencies: tightly coupled to `AsmPrinter`, `MCStreamer`, `MCContext`, `MCObjectFileInfo`, and MC expression construction using symbol subtraction.
- Integration role: backend emission helper used during assembly printing, not a standard IR/MIR pass.
- Risks: section format is ABI-like and versioned; offsets are relative to `CurrentFnSymForSize`, so symbol management must stay consistent with consumers.
- Study notes: emitted layout is simple: global header, function count, then for each function an address, record count, reserved field, and `(kind, fault offset, handler offset)` tuples.

## `sources/llvm-project/llvm/lib/CodeGen/FinalizeISel.cpp`
- Purpose: finalizes instruction selection by calling target lowering finalization, marking stack-adjusting instructions, and expanding ISel pseudos with custom inserters.
- Important symbols/config: `runImpl()` returns `{Changed, PreserveCFG}`; target hooks are `TargetLowering::finalizeLowering()` and `EmitInstrWithCustomInserter()`.
- Dependencies: `MachineFrameInfo`, `TargetInstrInfo::isFrameInstr`, `MachineInstr::isStackAligningInlineAsm`, machine/new-PM pass plumbing.
- Integration role: late ISel cleanup pass; if custom inserters create new blocks, CFG preservation is dropped in the new-PM result.
- Risks: custom inserters may replace current block and invalidate iterators, hence the local restart logic; pass assumes pseudos needing expansion are marked with `usesCustomInsertionHook()`.
- Study notes: this is a control-flow-sensitive expansion stage distinct from `ExpandPostRAPseudos`, which runs later and handles simpler post-RA pseudos.

## `sources/llvm-project/llvm/lib/CodeGen/FixupStatepointCallerSaved.cpp`
- Purpose: rewrites statepoints so deopt/live GC operands in caller-saved registers are spilled to stack slots visible after the call returns, compensating for register allocator limitations.
- Important symbols/config: flags `fixup-scs-extend-slot-size`, `fixup-allow-gcptr-in-csr`, `fixup-scs-enable-copy-propagation`, `fixup-max-csr-statepoints`; main helpers are `performCopyPropagation`, `FrameIndexesCache`, `RegReloadCache`, `StatepointState`, and `StatepointProcessor`.
- Dependencies: relies on `StatepointOpers`, `StackMaps` operand encoding, `MachineFrameInfo`, target preserved-register masks via calling convention, and target spill/reload hooks.
- Integration role: machine pass over functions with GC and `STATEPOINT` pseudos; rewrites operands to `IndirectMemRefOp`, adds MMOs, inserts spills before statepoint and reloads after, including shared landing-pad reloads.
- Risks: highly ABI/GC-contract sensitive; spill-slot reuse/extension and landing-pad sharing must stay consistent; copy propagation only handles simple copy patterns and register-size matches.
- Study notes: follow the pipeline per statepoint: discover physical regs to spill, allocate/reuse FI slots, optionally rewrite spill source through a copy, rebuild the statepoint operand list, then add reloads in normal and EH paths.

## `sources/llvm-project/llvm/lib/CodeGen/FuncletLayout.cpp`
- Purpose: reorders machine basic blocks so funclet-associated blocks become contiguous.
- Important symbols/config: `getEHScopeMembership(F)` provides per-block funclet IDs; `MachineFunction::sort()` reorders by that integer.
- Dependencies: uses EH analysis helpers and requires `NoVRegs` machine-function property.
- Integration role: machine pass for funclet-based EH personalities before outlined funclet emission.
- Risks: pass conservatively returns `true` whenever membership is non-empty, even if sort order was already unchanged; correctness depends on `getEHScopeMembership()` being appropriate for the target personality.
- Study notes: intentionally simple; it does no profile-aware placement, only contiguous grouping by EH scope ID.

## `sources/llvm-project/llvm/lib/CodeGen/GCEmptyBasicBlocks.cpp`
- Purpose: removes machine basic blocks containing no “real” code and rewires predecessors/jump tables to the lexical fallthrough successor.
- Important symbols/config: `removeEmptyBlocks()` skips the final block, EH pads, and address-taken blocks; “real code” excludes position markers, `IMPLICIT_DEF`, `KILL`, and debug instructions; statistic `NumEmptyBlocksRemoved`.
- Dependencies: `MachineJumpTableInfo`, `ReplaceUsesOfBlockWith`, successor maintenance, legacy/new-PM machine pass wrappers.
- Integration role: CFG cleanup pass after earlier transformations leave empty blocks behind.
- Risks: only fallthrough-based removal is implemented, so the last block and sensitive blocks remain; removal rewrites jump tables but does not attempt more complex EH/address-taken cases.
- Study notes: the pass is intentionally conservative and purely structural.

## `sources/llvm-project/llvm/lib/CodeGen/GCMetadata.cpp`
- Purpose: provides GC strategy/module/function metadata analyses and the legacy `GCModuleInfo` immutable pass.
- Important symbols/config: `CollectorMetadataAnalysis` builds a `GCStrategyMap` keyed by GC name; `GCFunctionAnalysis` produces `GCFunctionInfo`; `GCModuleInfo` caches `GCFunctionInfo` and strategy instances across legacy passes.
- Dependencies: `Function::hasGC()/getGC()`, module/function analysis manager proxies, and `getGCStrategy(Name)` factory.
- Integration role: foundational analysis layer used by GC lowering and machine GC analysis.
- Risks: invalidation is name-based: if a function references a GC strategy not already in the map, the module result invalidates; legacy and new-PM paths maintain parallel caching mechanisms.
- Study notes: separate the concerns: strategy discovery at module scope, per-function info objects, and the older immutable-pass cache.

## `sources/llvm-project/llvm/lib/CodeGen/GCMetadataPrinter.cpp`
- Purpose: instantiates the registry for `GCMetadataPrinter` plugins and defines trivial ctor/dtor bodies.
- Important symbols/config: `LLVM_INSTANTIATE_REGISTRY(GCMetadataPrinterRegistry)`.
- Dependencies: only the registry/template machinery in `GCMetadataPrinter.h`.
- Integration role: link-time anchor so GC metadata printer implementations can self-register.
- Risks: none visible beyond standard registry/linkage concerns.
- Study notes: effectively a glue file, not an algorithmic implementation.

## `sources/llvm-project/llvm/lib/CodeGen/GCRootLowering.cpp`
- Purpose: lowers legacy GC intrinsics (`gcread`, `gcwrite`, `gcroot`) and performs machine-level safe-point/root metadata collection.
- Important symbols/config: IR pass `LowerIntrinsics` calls `DoLowering()`; machine pass `GCMachineCodeAnalysis` inserts `GC_LABEL` after call safepoints and records stack offsets in `GCFunctionInfo`; `CouldBecomeSafePoint()` conservatively detects instructions before which roots must be initialized.
- Dependencies: `GCModuleInfo`/`GCFunctionAnalysis`, `MachineFrameInfo`, `TargetFrameLowering`, `TargetInstrInfo`, `IntrinsicInst`, and backend symbol creation through `MachineFunction` context.
- Integration role: two-stage GC pipeline: IR lowering replaces barriers with plain loads/stores and ensures roots are initialized; MIR analysis later records safepoints/frame offsets for the selected `GCStrategy`.
- Risks: only legacy `gcroot`-style infrastructure is handled here; root initialization is deliberately conservative and may add redundant null stores; machine safe-point discovery treats non-tail calls as safepoints.
- Study notes: read `DoLowering()` for IR rewriting, then `FindSafePoints()`/`FindStackOffsets()` for how backend metadata is attached to `GCFunctionInfo`.

## `sources/llvm-project/llvm/lib/CodeGen/GlobalISel/CMakeLists.txt`
- Purpose: defines the `LLVMGlobalISel` component library and its source inventory/link dependencies.
- Important symbols/config: source list includes translator, legalizer, combiner, regbankselect, selector, builders, and value-tracking pieces; depends on generated `intrinsics_gen`.
- Dependencies: links against `Analysis`, `CodeGen`, `CodeGenTypes`, `Core`, `MC`, `SelectionDAG`, `Support`, `Target`, `TransformUtils`; public headers come from `llvm/CodeGen/GlobalISel`.
- Integration role: build-system aggregation point for GlobalISel implementation units.
- Risks: library membership here controls compilation/link inclusion; omissions or dependency drift would surface as build/link failures rather than runtime behavior.
- Study notes: useful as a map of major GlobalISel subsystems and their rough layering.

## `sources/llvm-project/llvm/lib/CodeGen/GlobalISel/CSEInfo.cpp`
- Purpose: implements GlobalISel local machine-instruction CSE analysis, including instruction profiling, opcode policy, and change-observer integration.
- Important symbols/config: `UniqueMachineInstr` wraps `MachineInstr` for `FoldingSet`; `CSEConfigFull` vs `CSEConfigConstantOnly` decide which opcodes are CSE candidates; `GISelCSEInfo` owns `CSEMap`, `InstrMapping`, temporary-record handling, and verification.
- Dependencies: `MachineRegisterInfo` typing (`LLT`, RC/RB attrs) is part of profiling via `GISelInstProfileBuilder`; new and legacy analyses are both provided; observer hooks react to instruction creation/change/erase.
- Integration role: shared analysis backing GlobalISel builders/combines; default config varies with `CodeGenOptLevel`.
- Risks: CSE scope is local to an MBB in `getNodeIfExists()` despite global storage; operand profiling only handles a subset of operand kinds and asserts on unexpected implicit operands; invalidation correctness depends on all mutators notifying the observer.
- Study notes: profile structure is “MBB + opcode + dst typing + source operands + flags”; understanding `handleRecordedInsts()` is key because newly built instructions are staged before being canonicalized in the map.

## `sources/llvm-project/llvm/lib/CodeGen/GlobalISel/CSEMIRBuilder.cpp`
- Purpose: extends `MachineIRBuilder` with on-the-fly local CSE and some constant folding when building GlobalISel machine IR.
- Important symbols/config: `getDominatingInstrForID()` reuses or splices dominating equivalent instructions; `buildInstr`, `buildConstant`, and `buildFConstant` do opcode-specific constant folding before CSE lookup; `generateCopiesIfRequired()` handles reuse when destination regs differ.
- Dependencies: requires `GISelCSEInfo`, `GISelInstProfileBuilder`, `GISelChangeObserver`, `Utils.h` constant-folding helpers, and machine IR insertion state from the base builder.
- Integration role: front-end builder layer for GlobalISel legalization/combining/translation, reducing duplicate generic instructions as they are created.
- Risks: CSE is limited to opcodes enabled by `GISelCSEInfo`; reuse across differing destinations may require copies and is disallowed for some multi-def patterns; instruction splicing merges debug locations, which is correct-but-subtle metadata behavior.
- Study notes: the workflow is profile -> query `GISelCSEInfo` -> if hit, reuse/splice/copy; otherwise build normally and memoize. The builder also opportunistically folds many generic arithmetic/compare/cast cases before that lookup.
