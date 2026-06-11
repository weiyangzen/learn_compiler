## `sources/llvm-project/llvm/include/llvm/Transforms/Instrumentation/CFGMST.h`
Purpose: header-only template implementing CFG minimum spanning tree construction for instrumentation placement with union-find. Key symbols: `CFGMST<Edge, BBInfo>`, `AllEdges`, `BBInfos`, `buildEdges`, `computeMinimumSpanningTree`, `handleCoroSuspendEdge`; weights come from `BPI`, `BFI`, and optional loop-entry forcing via `LI`. Dependencies: CFG/loop/frequency/probability analyses plus `BasicBlockUtils`. Integration: reusable utility for profile/instrumentation passes to prefer hot/non-critical edges in MST and thus instrument fewer or safer edges. Risks/study notes: behavior depends on fake entry/exit edges, critical-edge multiplier, coroutine special-casing, and heuristics that bias entry over exit instrumentation; `Edge`/`BBInfo` must supply fields/methods assumed by the template.

## `sources/llvm-project/llvm/include/llvm/Transforms/Instrumentation/CGProfile.h`
Purpose: declares the call-graph profile pass entry point. Key symbols: `CGProfilePass(bool InLTO)`, `run(Module&, ModuleAnalysisManager&)`, private `InLTO`. Dependencies: new PM module infrastructure only in this header. Integration: module pass likely attaching/using call-graph profile metadata, with LTO-sensitive behavior exposed at construction. Risks/study notes: interface is minimal; the only visible policy knob is `InLTO`, so implementation likely branches substantially on LTO mode.

## `sources/llvm-project/llvm/include/llvm/Transforms/Instrumentation/ControlHeightReduction.h`
Purpose: declares a function pass to reduce conditional-branch depth on hot paths. Key symbols: `ControlHeightReductionPass`, default constructor, `run(Function&, FunctionAnalysisManager&)`. Dependencies: only new PM function-pass surface is exposed here. Integration: optimization/instrumentation-adjacent transform, probably scheduled after profile availability. Risks/study notes: no visible options or preserved-analysis detail, so tuning and legality constraints are entirely hidden in implementation.

## `sources/llvm-project/llvm/include/llvm/Transforms/Instrumentation/DataFlowSanitizer.h`
Purpose: declares the DataFlowSanitizer module pass and its ABI-list/file-system configuration. Key symbols: `DataFlowSanitizerPass`, `ABIListFiles`, `FS`, constructor defaults to `vfs::getRealFileSystem()`, `LLVM_ABI run`. Dependencies: VFS and module PM. Integration: instrumentation is parameterized by external ABI list files, making filesystem abstraction part of the pass contract. Risks/study notes: behavior can vary with injected `FileSystem`; external ABI lists are part of the effective build configuration.

## `sources/llvm-project/llvm/include/llvm/Transforms/Instrumentation/GCOVProfiler.h`
Purpose: declares gcov-style profiling instrumentation as a module pass. Key symbols: `GCOVProfilerPass`, `GCOVOptions`, `VFS`, `LLVM_ABI run`. Dependencies: `Instrumentation.h` for `GCOVOptions`, VFS, module PM. Integration: pass configuration is explicit and file-backed, so coverage format behavior is driven by `GCOVOptions` and filesystem-visible inputs/outputs. Risks/study notes: gcov compatibility and path handling likely depend on options and VFS wiring rather than IR alone.

## `sources/llvm-project/llvm/include/llvm/Transforms/Instrumentation/HWAddressSanitizer.h`
Purpose: declares HWASan module instrumentation and shared access-info bit encoding. Key symbols: `HWAddressSanitizerOptions` (`CompileKernel`, `Recover`, `DisableOptimization`), `HWAddressSanitizerPass`, `printPipeline`, namespace `HWASanAccessInfo` with bit positions and `RuntimeMask`. Dependencies: pass manager, `function_ref`, `raw_ostream`. Integration: options control codegen/runtime contract, while `HWASanAccessInfo` is explicitly shared with the backend/runtime and therefore ABI-relevant. Risks/study notes: the access-info enum layout is a binary contract; changes would affect pass/backend/runtime interoperability.

## `sources/llvm-project/llvm/include/llvm/Transforms/Instrumentation/InstrProfiling.h`
Purpose: declares lowering of frontend/IR profile instrumentation to runtime form. Key symbols: `InstrProfilingLoweringPass`, stored `InstrProfOptions`, `IsCS`, `LLVM_ABI run`. Dependencies: `Instrumentation.h` for profiling options and module PM. Integration: module pass bridges earlier instrumentation to final runtime data structures, including context-sensitive mode. Risks/study notes: `Options` and `IsCS` are immutable pass state, so pipeline construction determines output format behavior.

## `sources/llvm-project/llvm/include/llvm/Transforms/Instrumentation/KCFI.h`
Purpose: declares generic KCFI lowering for targets without backend support for operand-bundle lowering. Key symbols: `KCFIPass`, `LLVM_ABI run(Function&, FunctionAnalysisManager&)`. Dependencies: function PM only. Integration: frontend/midend fallback for control-flow integrity checks on indirect calls. Risks/study notes: target/backend capability detection is not visible here, but this pass exists specifically to preserve KCFI semantics when backend lowering is absent.

## `sources/llvm-project/llvm/include/llvm/Transforms/Instrumentation/LowerAllowCheckPass.h`
Purpose: declares a pass that removes optional expensive checks such as hot-path UBSan traps. Key symbols: `LowerAllowCheckPass::Options` (`cutoffs`, `runtime_check`), `IsRequested`, `printPipeline`, stored `Opts`. Dependencies: function PM and `Pass.h`. Integration: pass behavior is externally configurable via cutoffs/runtime-check selection, implying command-line or pipeline-driven tuning. Risks/study notes: semantics depend heavily on option values; this is a transformation that intentionally trades checking strength for performance.

## `sources/llvm-project/llvm/include/llvm/Transforms/Instrumentation/MemProfInstrumentation.h`
Purpose: declares function and module passes for memory-profiler instrumentation. Key symbols: `MemProfilerPass`, `ModuleMemProfilerPass`, both `LLVM_ABI`, both required-pass mixins. Dependencies: function/module PM. Integration: split API suggests per-function access instrumentation plus module-level setup or allocation profiling wiring. Risks/study notes: comments frame runtime replacement of `malloc`/`free` as part of the model, so runtime linkage is part of the effective contract.

## `sources/llvm-project/llvm/include/llvm/Transforms/Instrumentation/MemProfUse.h`
Purpose: declares profile-use-side MemProf pass plus utility routines for IR/profile correlation. Key symbols: `MemProfUsePass`, `annotateGlobalVariables`, `MemoryProfileFileName`, `FS`; namespace `memprof` functions `extractCallsFromIR`, `computeUndriftMap`, `LocToLocMap`. Dependencies: profiling data types (`DataAccessProf`, `MemProf`), VFS, `IndexedInstrProfReader`, `TargetLibraryInfo`. Integration: this is the bridge from offline memory profile data back into IR annotations, including call extraction and source-location drift correction. Risks/study notes: profile matching is location/GUID-sensitive; undrifting logic indicates fragility under source/IR movement.

## `sources/llvm-project/llvm/include/llvm/Transforms/Instrumentation/MemorySanitizer.h`
Purpose: declares MemorySanitizer module instrumentation and its option bundle. Key symbols: `MemorySanitizerOptions` (`Kernel`, `TrackOrigins`, `Recover`, `EagerChecks`), ABI constructor overload, `MemorySanitizerPass`, `printPipeline`. Dependencies: module PM and `function_ref`. Integration: pass inserts runtime calls and exposes a compact option object used at pipeline construction. Risks/study notes: option combinations materially change runtime cost/diagnostic quality; comments note declaration insertion behavior when runtime hooks are absent.

## `sources/llvm-project/llvm/include/llvm/Transforms/Instrumentation/NumericalStabilitySanitizer.h`
Purpose: declares NSan module pass for duplicated higher-precision floating-point computation. Key symbols: `NumericalStabilitySanitizerPass`, `LLVM_ABI run(Module&, ModuleAnalysisManager&)`. Dependencies: module PM. Integration: sanitizer-style instrumentation pass with no visible knobs in this header. Risks/study notes: lack of options here implies any policy switches live elsewhere; interface is intentionally narrow.

## `sources/llvm-project/llvm/include/llvm/Transforms/Instrumentation/PGOCtxProfFlattening.h`
Purpose: declares contextual PGO profile-flattening pass. Key symbols: `PGOCtxProfFlatteningPass(bool IsPreThinlink)`, stored `IsPreThinlink`, `run(Module&, ModuleAnalysisManager&)`. Dependencies: module PM. Integration: pass is phase-sensitive around ThinLTO, with explicit pre-thinlink mode encoded in constructor state. Risks/study notes: flattening behavior likely differs across LTO stages; that staging is the only visible control.

## `sources/llvm-project/llvm/include/llvm/Transforms/Instrumentation/PGOCtxProfLowering.h`
Purpose: declares contextual PGO instrumentation lowering and a helper pass preventing inlining of non-prevailing copies. Key symbols: `PGOCtxProfLoweringPass`, static `isCtxIRPGOInstrEnabled`, `NoinlineNonPrevailing`. Dependencies: module PM. Integration: supports contextual IR PGO and protects GUID/profile consistency across ThinLTO/linking by blocking inlining of overrideable copies. Risks/study notes: comments make cross-link prevailing-copy semantics central; this is profile-correctness plumbing, not just profitability tuning.

## `sources/llvm-project/llvm/include/llvm/Transforms/Instrumentation/PGOForceFunctionAttrs.h`
Purpose: declares a module pass that forces function attributes based on PGO cold-function policy. Key symbols: `PGOForceFunctionAttrsPass(PGOOptions::ColdFuncOpt)`, stored `ColdType`, `run`. Dependencies: `PGOOptions`. Integration: module-level attribute adjustment pass driven by global PGO policy. Risks/study notes: no other knobs are visible, so attribute forcing is coarse-grained and policy-enum based.

## `sources/llvm-project/llvm/include/llvm/Transforms/Instrumentation/PGOInstrumentation.h`
Purpose: main IR-based PGO interface header covering generation, use, ICP, memop size optimization, and metadata helpers. Key symbols: `PGOInstrumentationGenCreateVar`, `PGOInstrumentationType`, `PGOInstrumentationGen`, `PGOInstrumentationUse`, `PGOIndirectCallPromotion`, `PGOMemOPSizeOpt`, plus `setProfMetadata` and `setIrrLoopHeaderMetadata`. Dependencies: VFS, command-line support, module/function PM, IR metadata helpers. Integration: central API surface for IR PGO pipelines, including CSPGO/CTXPROF creation-before-linking requirements and profile-use file remapping. Risks/study notes: external profile filenames and remapping files are part of pass semantics; helper metadata routines are a visible contract for downstream consumers.

## `sources/llvm-project/llvm/include/llvm/Transforms/Instrumentation/RealtimeSanitizer.h`
Purpose: declares module pass for realtime-safety instrumentation setup. Key symbols: `RealtimeSanitizerPass`, `LLVM_ABI run`. Dependencies: module PM. Integration: comments tie it to `compiler-rt` RTSan runtime and ctor/init creation, plus function entry/exit hooks for annotated functions. Risks/study notes: runtime ABI is external and important even though hooks are not declared here.

## `sources/llvm-project/llvm/include/llvm/Transforms/Instrumentation/SanitizerBinaryMetadata.h`
Purpose: declares module pass emitting sanitizer metadata for binary-analysis sanitizers. Key symbols: `SanitizerBinaryMetadataOptions` (`Covered`, `Atomics`, `UAR`), bit constants, section-name constants `sanmd_covered`/`sanmd_atomics`, `IgnorelistFiles`, `VFS`. Dependencies: VFS, `Instrumentation.h`, module/function IR types. Integration: explicitly post-optimization metadata emission with ignorelist and section-name ABI surface. Risks/study notes: bit positions and section strings are binary-tooling contracts; ignorelists and VFS make emitted metadata environment-dependent.

## `sources/llvm-project/llvm/include/llvm/Transforms/Instrumentation/SanitizerCoverage.h`
Purpose: declares sanitizer coverage instrumentation pass. Key symbols: `SanitizerCoveragePass`, `SanitizerCoverageOptions`, `VFS`, `Allowlist`, `Blocklist`. Dependencies: `SpecialCaseList`, VFS, `Instrumentation.h`. Integration: module pass instruments functions, adds init calls/globals, and filters instrumentation via allow/block lists. Risks/study notes: filtering policy is file-driven and persisted in pass state; coverage layout/runtime init are external contracts.

## `sources/llvm-project/llvm/include/llvm/Transforms/Instrumentation/ThreadSanitizer.h`
Purpose: declares TSan function and module passes. Key symbols: `ThreadSanitizerPass`, `ModuleThreadSanitizerPass`, both `LLVM_ABI run`. Dependencies: function/module PM. Integration: split between per-function race-check instrumentation and module-level ctor/init setup. Risks/study notes: comments are partly malformed in the header, but runtime declaration insertion and global setup are still part of the visible design.

## `sources/llvm-project/llvm/include/llvm/Transforms/Instrumentation/TypeSanitizer.h`
Purpose: declares TySan module pass. Key symbols: `TypeSanitizerPass`, `LLVM_ABI run`. Dependencies: module PM. Integration: minimal module instrumentation interface only. Risks/study notes: no options or helper APIs are exposed here, so all policy is hidden.

## `sources/llvm-project/llvm/include/llvm/Transforms/ObjCARC.h`
Purpose: legacy/new-PM pass declarations for ObjC ARC scalar transforms. Key symbols: legacy factory `createObjCARCContractPass`, new-PM passes `ObjCARCOptPass`, `ObjCARCContractPass`, `ObjCARCExpandPass`, `PAEvalPass`. Dependencies: function PM plus legacy `Pass`. Integration: mixed compatibility layer between legacy and new PM for ARC cleanup/expansion/evaluation. Risks/study notes: `ObjCARCExpandPass` takes `Function &M` in `run`, likely a naming typo only; this header is interface glue across pass-manager eras.

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar.h`
Purpose: umbrella legacy-pass factory header for scalar transformations. Key symbols: numerous `create*Pass` factories, `InferAddressSpacesID`, `SimplifyCFGOptions`/callback overload for CFG simplification. Dependencies: legacy `Pass`/`FunctionPass`, `SimplifyCFGOptions`, `<functional>`. Integration: central legacy-PM construction API for scalar optimization pipeline assembly. Risks/study notes: this is declaration-only but still important for pipeline ABI/stability; options exposed here are coarse-grained compared with newer per-pass class APIs.

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/ADCE.h`
Purpose: declares aggressive dead code elimination under new PM. Key symbols: `ADCEPass`, `run(Function&, FunctionAnalysisManager&)`. Dependencies: function PM. Integration: function-level DCE pass positioned as stronger than basic DCE, especially around loops. Risks/study notes: no options are exposed; behavior is entirely implied by comments and implementation elsewhere.

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/AlignmentFromAssumptions.h`
Purpose: declares pass using `llvm.assume` plus ScalarEvolution to infer stronger alignment. Key symbols: `AlignmentFromAssumptionsPass`, old-PM glue `runImpl`, stateful `SE`/`DT` pointers, helpers `extractAlignmentInfo` and `processAssumption`. Dependencies: `AssumptionCache`, `ScalarEvolution`, `DominatorTree`, SCEV APIs. Integration: analysis-driven canonicalization that upgrades alignments for loads/stores/intrinsics from assumptions. Risks/study notes: pass stores analysis pointers as mutable state; correctness depends on careful SCEV interpretation of assumption operands.

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/AnnotationRemarks.h`
Purpose: declares pass emitting optimization remarks for `!annotation` metadata. Key symbols: `AnnotationRemarksPass`, required-pass mixin, `run`. Dependencies: function PM. Integration: diagnostics/reporting utility rather than IR optimizer. Risks/study notes: no options or output sink are exposed, so remark routing is managed elsewhere.

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/BDCE.h`
Purpose: declares bit-tracking dead code elimination. Key symbols: `BDCEPass`, `run`. Dependencies: function PM. Integration: specialized DCE pass for instructions whose deadness is partial at bit granularity. Risks/study notes: interface reveals no tunables; usefulness depends on implementation’s bit-liveness precision.

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/CallSiteSplitting.h`
Purpose: declares function pass for call-site splitting. Key symbols: `CallSiteSplittingPass`, `run`. Dependencies: function PM. Integration: CFG/value-specialization transform to expose better call-site conditions or arguments. Risks/study notes: header is intentionally minimal; profitability/legal conditions are hidden.

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/ConstantHoisting.h`
Purpose: declares the full constant-hoisting implementation surface. Key symbols: internal namespace `consthoist` types (`ConstantUser`, `ConstantCandidate`, `RebasedConstantInfo`, `ConstantInfo`), `ConstantHoistingPass`, extensive helper methods and state (`TTI`, `DT`, `BFI`, `PSI`, candidate/info vectors, `ClonedCastMap`). Dependencies: target cost model, dominance, block frequency, profile summary, IR constant/GEP machinery. Integration: profitability-driven transform for expensive integer constants and simple constant-GEP expressions before codegen. Risks/study notes: this header exposes substantial algorithm structure; correctness/profitability hinge on candidate collection, rebasing, insertion-point selection, and cleanup of cloned casts.

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/ConstraintElimination.h`
Purpose: declares function pass that removes redundant constraints. Key symbols: `ConstraintEliminationPass`, `run`. Dependencies: function PM only here. Integration: likely works after value-range/assumption analyses to simplify branches/checks. Risks/study notes: no option surface; semantics depend on hidden constraint system.

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/CorrelatedValuePropagation.h`
Purpose: declares correlated value propagation. Key symbols: `CorrelatedValuePropagationPass`, `run`. Dependencies: function PM. Integration: classic CFG/value reasoning pass for simplifying instructions under branch correlations. Risks/study notes: interface is thin, so preserved analyses and exact lattice behavior are implementation-defined.

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/DCE.h`
Purpose: declares basic DCE and redundant debug-instruction elimination. Key symbols: `DCEPass`, `RedundantDbgInstEliminationPass`, both `run`. Dependencies: function PM. Integration: lightweight cleanup passes commonly used throughout pipelines. Risks/study notes: debug-instruction cleanup is separated, so debug preservation policy can be scheduled independently.

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/DFAJumpThreading.h`
Purpose: declares DFA-based jump threading for switches in loops. Key symbols: `DFAJumpThreadingPass`, `run`. Dependencies: function PM. Integration: specialized control-flow simplifier distinct from general `JumpThreadingPass`. Risks/study notes: scope is intentionally narrow per comment; applicability depends on loop/switch pattern recognition.

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/DeadStoreElimination.h`
Purpose: declares dead-store elimination pass. Key symbols: `DSEPass`, `run`. Dependencies: function PM. Integration: despite comment describing trivial local DSE, this is the public new-PM interface for the pass. Risks/study notes: header comments may lag implementation sophistication; do not assume purely basic-block-local behavior from the API alone.

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/DivRemPairs.h`
Purpose: declares transform to hoist/decompose integer div/rem pairs. Key symbols: `DivRemPairsPass`, `run`. Dependencies: function PM. Integration: codegen- and CFG-improving arithmetic canonicalization. Risks/study notes: focused transform with no visible policy knobs.

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/DropUnnecessaryAssumes.h`
Purpose: declares pass dropping low-value `llvm.assume` intrinsics. Key symbols: `DropUnnecessaryAssumesPass(bool DropDereferenceable)`, stored flag, `run`. Dependencies: function PM. Integration: cleanup/pass pipeline size-control pass, optionally more aggressive for dereferenceability assumptions. Risks/study notes: toggling `DropDereferenceable` directly changes optimization opportunity vs. IR noise tradeoff.

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/EarlyCSE.h`
Purpose: declares fast dominator-tree-based CSE. Key symbols: `EarlyCSEPass(bool UseMemorySSA)`, `printPipeline`, `UseMemorySSA`. Dependencies: function PM, `raw_ostream`, `function_ref`. Integration: early cheap redundancy elimination pass with optional MemorySSA-backed memory reasoning. Risks/study notes: `UseMemorySSA` materially changes analysis dependencies and behavior.

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/ExpandMemCmp.h`
Purpose: declares expansion of `memcmp` into loads/comparisons. Key symbols: `ExpandMemCmpPass`, `run`. Dependencies: function PM. Integration: late scalarization/canonicalization for library calls. Risks/study notes: expansion may trade code size for optimization/codegen opportunities; no visible tunables.

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/FlattenCFG.h`
Purpose: declares iterative CFG flattening function pass. Key symbols: `FlattenCFGPass`, `run`. Dependencies: function PM. Integration: wrapper around FlattenCFG utility for repeated application until convergence. Risks/study notes: can significantly reshape branch structure; comments imply utility-driven implementation rather than standalone algorithm here.

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/Float2Int.h`
Purpose: declares range-driven float-to-int demotion pass. Key symbols: `Float2IntPass`, old-PM glue `runImpl`, analysis helpers (`findRoots`, `calcRange`, `walkBackwards`, `validateAndTransform`, `convert`) and state maps for ranges/equivalence/converted values. Dependencies: `DominatorTree`, `ConstantRange`, `EquivalenceClasses`, `DataLayout`. Integration: transforms losslessly representable FP computations into integer domain. Risks/study notes: correctness depends on conservative range computation and cleanup of partially converted state.

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/GVN.h`
Purpose: major public interface for classic GVN, GVN hoist, and GVN sink. Key symbols: `GVNOptions`, `GVNPass`, nested `ValueTable` and `LeaderMap`, many PRE/load-elimination helpers, legacy factory `createGVNPass`, `GVNHoistPass`, `GVNSinkPass`. Dependencies: AA, domtree, MemDep, MemorySSA, loop info, optimization remarks, complex IR/value-numbering state. Integration: core scalar optimization pass with configurable PRE and memory-analysis strategy; also exports legacy/new-PM construction points. Risks/study notes: this header exposes large algorithmic surface and mutable state; option combinations around MemDep/MemorySSA/PRE are central to compile-time vs. optimization tradeoffs.

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/GVNExpression.h`
Purpose: declares the expression-class hierarchy used by GVN. Key symbols: `GVNExpression::ExpressionType`, base `Expression`, `BasicExpression`, memory-aware subclasses (`CallExpression`, `LoadExpression`, `StoreExpression`), `AggregateValueExpression`, `PHIExpression`, `VariableExpression`, `ConstantExpression`, `UnknownExpression`, plus inserter helpers. Dependencies: `MemorySSA`, bump allocation, recycler utilities, IR instruction/value types. Integration: internal-but-public representation for hashing/equality of value-numbered expressions. Risks/study notes: hash/equality intentionally ignore some type tags in specific cases; memory-leader fields are part of semantic identity for memory expressions.

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/GuardWidening.h`
Purpose: declares guard-widening for functions and loops. Key symbols: `GuardWideningPass` overloads of `run` for `Function` and `Loop`. Dependencies: loop analysis manager and function PM. Integration: can participate both in loop pipeline and function pipeline to combine `llvm.experimental.guard` checks. Risks/study notes: widening legality depends on guard semantics; dual entry points mean scheduling context matters.

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/IVUsersPrinter.h`
Purpose: declares a printer pass for loop induction-variable users. Key symbols: `IVUsersPrinterPass(raw_ostream&)`, stored `OS`, `run(Loop&, ...)`. Dependencies: loop analysis manager and output stream. Integration: diagnostics/inspection utility, not an optimizer. Risks/study notes: output destination is injected directly, which is the whole configurable surface.

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/IndVarSimplify.h`
Purpose: declares loop induction-variable simplification. Key symbols: `IndVarSimplifyPass(bool WidenIndVars)`, stored flag, `run`. Dependencies: loop analysis manager. Integration: canonical loop-strengthening/simplification pass with optional IV widening. Risks/study notes: `WidenIndVars` affects legality/profitability tradeoffs and downstream codegen shape.

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/InductiveRangeCheckElimination.h`
Purpose: declares IRCE function pass. Key symbols: `IRCEPass`, `run`. Dependencies: function PM. Integration: transforms loops by eliminating inductive range checks. Risks/study notes: loop-specific behavior is hidden behind a function-pass wrapper, so it likely orchestrates multiple analyses internally.

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/InferAddressSpaces.h`
Purpose: declares address-space inference pass. Key symbols: `InferAddressSpacesPass`, constructors with optional explicit `AddressSpace`, stored `FlatAddrSpace`, `run`. Dependencies: function PM. Integration: target-driven or explicitly configured canonicalization of `addrspacecast` users. Risks/study notes: explicit address-space override can change semantics/profitability assumptions relative to target defaults.

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/InferAlignment.h`
Purpose: declares pass inferring stronger alignments from known trailing-zero bits. Key symbols: `InferAlignmentPass`, `run`. Dependencies: function PM. Integration: lightweight memory-op annotation improvement pass. Risks/study notes: no explicit knobs; relies on analysis precision elsewhere.

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/InstSimplifyPass.h`
Purpose: declares restricted instruction-simplification pass. Key symbols: `InstSimplifyPass`, `run`. Dependencies: function PM. Integration: pass-form exposure of `instsimplify`, useful when no new instructions/fixed-point iteration are desired. Risks/study notes: intentionally weaker than `instcombine`; comments clearly delimit expected use.

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/JumpTableToSwitch.h`
Purpose: declares pass converting jump-table patterns back to switches. Key symbols: `JumpTableToSwitchPass(bool InLTO)`, stored `InLTO`, `run`. Dependencies: function PM. Integration: reverse-lowering/canonicalization pass, with LTO-sensitive metadata behavior per comment. Risks/study notes: `InLTO` is retained until metadata moves to GUIDs; that comment points to a known technical debt.

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/JumpThreading.h`
Purpose: declares the main jump-threading implementation surface. Key symbols: `JumpThreadingPass`, extensive state (`TLI`, `TTI`, `LVI`, `AA`, `DTU`, `BFI`, `BPI`, loop-header tracking, unreachable set, duplication thresholds), many helper APIs for threading, unfolding selects, guard threading, and analysis management. Dependencies: value inference, CFG/profile analyses, domtree updater, value mapping. Integration: major CFG simplifier that duplicates blocks/threads edges while updating analyses and optionally using profile data. Risks/study notes: correctness/perf hinge on SSA updates, critical-edge handling, and analysis invalidation; the header shows this pass is stateful and nontrivial.

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/LICM.h`
Purpose: declares loop-invariant code motion for single loops and loop nests. Key symbols: CLI-exposed globals `SetLicmMssaOptCap`/`SetLicmMssaNoAccForPromotionCap`, `LICMOptions`, `LICMPass`, `LNICMPass`, `printPipeline`. Dependencies: loop analysis manager and command-line options. Integration: canonical loop optimization pass with MemorySSA tuning caps and speculation control surfaced as explicit options. Risks/study notes: CLI globals are part of pass behavior; promotion/speculation limits are visible performance knobs.

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/LoopAccessAnalysisPrinter.h`
Purpose: declares printer for loop-access analysis results. Key symbols: `LoopAccessInfoPrinterPass(raw_ostream&, bool AllowPartial)`, stored `OS` and `AllowPartial`, `run(Function&, ...)`. Dependencies: function PM plus loop-analysis reporting. Integration: analysis inspection tool rather than transform. Risks/study notes: `AllowPartial` affects report completeness/policy.

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/LoopBoundSplit.h`
Purpose: declares loop-bound splitting pass. Key symbols: `LoopBoundSplitPass`, `run(Loop&, ...)`. Dependencies: loop analysis manager. Integration: canonical loop transform that splits one loop into two phases around an induction-based condition. Risks/study notes: transform fundamentally rewrites loop structure; legality depends on specific induction/branch patterns.

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/LoopDataPrefetch.h`
Purpose: declares loop data prefetch insertion as a function pass. Key symbols: `LoopDataPrefetchPass`, `run`. Dependencies: function PM. Integration: profile/target-informed loop optimization surface with no visible tuning in this header. Risks/study notes: inserting prefetches is target-sensitive; lack of visible options means external configuration likely lives elsewhere.

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/LoopDeletion.h`
Purpose: declares loop-deletion pass. Key symbols: `LoopDeletionPass`, `run(Loop&, ...)`. Dependencies: loop analysis manager. Integration: removes provably dead or redundant loops inside the loop pipeline. Risks/study notes: no option surface; preserved-analysis behavior is implementation-defined.

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/LoopDistribute.h`
Purpose: declares loop distribution function pass. Key symbols: `LoopDistributePass`, `run`. Dependencies: function PM. Integration: dependence-breaking transform intended to expose vectorizable pieces of a loop. Risks/study notes: distribution can increase code size and CFG complexity; profitability controls are not exposed here.

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/LoopFlatten.h`
Purpose: declares loop-flattening loop-nest pass. Key symbols: `LoopFlattenPass`, `run(LoopNest&, ...)`. Dependencies: loop analysis manager and `LoopNest`. Integration: loop-nest optimization pass, so it plugs into the loop-pass-manager nest mode rather than single-loop mode. Risks/study notes: nest-based scheduling matters for this pass.

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/LoopFuse.h`
Purpose: declares loop-fusion function pass. Key symbols: `LoopFusePass`, `run`. Dependencies: function PM. Integration: loop locality/profitability transform at function scope. Risks/study notes: fusion legality is hidden; no exposed knobs for aggressiveness.

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/LoopIdiomRecognize.h`
Purpose: declares loop idiom recognition and its shared disable flags. Key symbols: `DisableLIRP` static booleans (`All`, `Memset`, `Memcpy`, `Strlen`, `Wcslen`, `HashRecognize`), `LoopIdiomRecognizePass`. Dependencies: loop analysis manager. Integration: loop-to-library/canonical idiom replacement pass with globally visible feature-disable flags. Risks/study notes: static flags are effectively process-global configuration and affect all uses of the pass.

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/LoopInstSimplify.h`
Purpose: declares lightweight loop-body instruction simplification. Key symbols: `LoopInstSimplifyPass`, `run`. Dependencies: loop analysis manager. Integration: cheap cleanup pass in loop pipelines. Risks/study notes: intentionally narrow scope compared with broader scalar simplification passes.

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/LoopInterchange.h`
Purpose: declares loop interchange as a loop-nest pass. Key symbols: `LoopInterchangePass`, `run(LoopNest&, ...)`. Dependencies: loop analysis manager. Integration: loop-nest reordering transform; scheduling in nest mode is important. Risks/study notes: no visible options; profitability/legality likely target/data-layout dependent.

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/LoopLoadElimination.h`
Purpose: declares pass forwarding loads around loop backedges. Key symbols: `LoopLoadEliminationPass`, `run(Function&, ...)`. Dependencies: function PM. Integration: loop-focused optimization exposed as function pass, likely because it coordinates function-level analyses. Risks/study notes: comments emphasize use across iterations; correctness depends on memory/dependence reasoning hidden from the header.

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/LoopPassManager.h`
Purpose: declares LLVM’s specialized loop pass manager, adaptor, and updater infrastructure. Key symbols: partial specialization `PassManager<Loop,...>`, `LoopPassManager`, `RequireAnalysisLoopPass`, `FunctionToLoopPassAdaptor`, `LPMUpdater`, `PrintLoopPass`, template `createFunctionToLoopPassAdaptor`. Dependencies: loop analyses, pass instrumentation, LCSSA, LoopSimplify, worklists, `LoopNest`. Integration: core scheduling/analysis-preservation framework ensuring simplified/LCSSA loops and orderly innermost-to-outermost traversal. Risks/study notes: this header defines important pipeline invariants and mutation protocol; passes that change loop nests must use `LPMUpdater` correctly or analysis state/worklists break.

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/LoopPredication.h`
Purpose: declares guard-based loop predication pass. Key symbols: `LoopPredicationPass`, `run`. Dependencies: loop analysis manager. Integration: widens range checks across iterations to hoist them out of loops. Risks/study notes: dependent on guard/range semantics; no visible tuning.

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/LoopRotation.h`
Purpose: declares loop rotation with explicit policy flags. Key symbols: `LoopRotatePass(bool EnableHeaderDuplication, bool PrepareForLTO, bool CheckExitCount)`, `printPipeline`. Dependencies: loop analysis manager. Integration: canonical loop-shape transform with LTO-aware and profitability/safety knobs. Risks/study notes: constructor flags directly control structural aggressiveness.

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/LoopSimplifyCFG.h`
Purpose: declares loop-local CFG cleanup pass. Key symbols: `LoopSimplifyCFGPass`, `run`. Dependencies: loop analysis manager. Integration: helper cleanup pass intended to assist other loop transforms by canonicalizing problematic CFGs. Risks/study notes: purpose is explicitly supportive; it should be studied alongside loop passes it unblocks.

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/LoopSink.h`
Purpose: declares profile-guided sinking of loop-invariant code into loops. Key symbols: `LoopSinkPass`, `run(Function&, ...)`. Dependencies: function PM. Integration: separate from loop pipeline by design because it intentionally sacrifices invariance to reduce expected execution frequency. Risks/study notes: comments make scheduling important: it should run after mainstream loop optimization, not before.

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/LoopStrengthReduce.h`
Purpose: declares loop strength reduction. Key symbols: `LoopStrengthReducePass`, `run`. Dependencies: loop analysis manager. Integration: target/codegen-facing induction-expression rewrite pass in loop pipeline. Risks/study notes: no knobs exposed; effectiveness is target-dependent.

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/LoopTermFold.h`
Purpose: declares loop terminator folding pass. Key symbols: `LoopTermFoldPass`, `run`. Dependencies: loop analysis manager. Integration: intended immediately after LSR per umbrella comments, rewriting terminator IV uses in terms of other IVs. Risks/study notes: narrow pass with scheduling sensitivity.

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/LoopUnrollAndJamPass.h`
Purpose: declares loop-unroll-and-jam as a loop-nest pass. Key symbols: `LoopUnrollAndJamPass(int OptLevel)`, stored `OptLevel`, `run`. Dependencies: loop analysis manager. Integration: loop-nest transform with optimization-level tuning. Risks/study notes: nest-mode scheduling and code-size/perf tradeoffs are implicit in `OptLevel`.

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/LoopUnrollPass.h`
Purpose: declares full-unroll and general unroll passes plus option bundle. Key symbols: global `ForgetSCEVInLoopUnroll`, `LoopFullUnrollPass`, `LoopUnrollOptions` with many optional flags and `FullUnrollMaxCount`, `LoopUnrollPass`, `printPipeline`. Dependencies: loop/function PM, command-line, `std::optional`. Integration: main unrolling API surface, with explicit control over partial/runtime/peeling/upper-bound/profile-based peeling and SCEV invalidation strategy. Risks/study notes: many policy knobs materially affect compile time and code growth; loop pass vs. function pass split reflects differing analysis needs.

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/LoopVersioningLICM.h`
Purpose: declares LICM loop versioning pass. Key symbols: `LoopVersioningLICMPass`, `run(Loop&, ...)`. Dependencies: loop analysis manager. Integration: specialized helper around LICM to create versioned loops when alias/runtime checks enable more motion. Risks/study notes: versioning implies code duplication and guard generation, though mechanics are hidden.

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/LowerAtomicPass.h`
Purpose: declares pass lowering atomic intrinsics in non-preemptible environments. Key symbols: `LowerAtomicPass`, required-pass mixin, `run(Function&, ...)`. Dependencies: function PM. Integration: target/environment-specific canonicalization from atomic to non-atomic intrinsics. Risks/study notes: safety depends entirely on environment assumptions stated in comments.

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/LowerConstantIntrinsics.h`
Purpose: declares utility and pass for lowering remaining constant/objectsize-style intrinsics. Key symbols: free function `lowerConstantIntrinsics`, `LowerConstantIntrinsicsPass`. Dependencies: `TargetLibraryInfo`, optional `DominatorTree`, function PM. Integration: complements instsimplify/instcombine by forcing residual constant intrinsics to constants and enabling branch cleanup. Risks/study notes: pass explicitly lowers even when values are unknown/nonconstant, so semantics are about conservative constant materialization rules defined elsewhere.

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/LowerExpectIntrinsic.h`
Purpose: declares lowering of `llvm.expect` to branch-weight metadata. Key symbols: `LowerExpectIntrinsicPass`, `LLVM_ABI run`. Dependencies: function PM. Integration: early probability/frequency pipeline step that removes expect intrinsics after converting them to metadata. Risks/study notes: branch metadata becomes the downstream contract; after this pass, later passes no longer see intrinsic calls.

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/LowerGuardIntrinsic.h`
Purpose: declares lowering of guard intrinsics to deopt-style conditional calls. Key symbols: `LowerGuardIntrinsicPass`, `run`. Dependencies: function PM. Integration: terminal lowering step for guards; comments note that widening is no longer possible afterward. Risks/study notes: scheduling relative to guard-widening/make-guards-explicit is important.

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/LowerMatrixIntrinsics.h`
Purpose: declares lowering of matrix intrinsics to vector operations. Key symbols: `LowerMatrixIntrinsicsPass(bool Minimal)`, stored `Minimal`, `printPipeline`, `run`. Dependencies: function PM. Integration: matrix-IR lowering pass with a visible minimal mode. Risks/study notes: `Minimal` likely preserves more structure for later stages; pipeline placement matters.

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/LowerWidenableCondition.h`
Purpose: declares lowering of `llvm.widenable.condition` to constant true. Key symbols: `LowerWidenableConditionPass`, `run`. Dependencies: function PM. Integration: cleanup/finalization pass once widenability is no longer needed. Risks/study notes: must run after any pass that relies on widenable-condition semantics.

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/MakeGuardsExplicit.h`
Purpose: declares transform from guard intrinsic form to explicit widenable branch form. Key symbols: `MakeGuardsExplicitPass`, `run`. Dependencies: function PM. Integration: preserves guard widenability while moving representation into CFG form with deopt block and `llvm.experimental.widenable.condition`. Risks/study notes: distinct from `LowerGuardIntrinsic`; scheduling determines whether widenability is preserved or discarded.

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/MemCpyOptimizer.h`
Purpose: declares the main memcpy/memset/load-store optimization pass. Key symbols: `MemCpyOptPass`, analysis pointers (`TLI`, `AA`, `AC`, `DT`, `PDT`, `MSSA`, `MSSAU`, `EEA`) and many helpers for store/memcpy/memmove/memset processing, call-slot optimization, stack moves, and instruction erasure. Dependencies: memory SSA, alias analysis, escape analysis, dominance/post-dominance, target library info. Integration: central memory-intrinsic canonicalizer and optimizer at function scope. Risks/study notes: highly analysis-dependent and stateful; visible helper surface suggests many distinct transforms sharing one pass, so preserved analyses are delicate.

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/MergeICmps.h`
Purpose: declares merge-icmp pass. Key symbols: `MergeICmpsPass`, `run`. Dependencies: function PM. Integration: canonicalization/optimization pass for sequences of integer comparisons, likely to enable memcmp-style lowering or vectorization. Risks/study notes: no visible configurability.

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/MergedLoadStoreMotion.h`
Purpose: declares load/store hoisting/sinking across diamond CFGs. Key symbols: `MergedLoadStoreMotionOptions` with `SplitFooterBB`, `MergedLoadStoreMotionPass`, `printPipeline`. Dependencies: function PM and `function_ref`. Integration: CFG-local memory-motion optimization pass with explicit footer-splitting policy. Risks/study notes: diamond-only algorithm per comments; splitting option affects CFG shape and downstream passes.

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/NaryReassociate.h`
Purpose: declares n-ary reassociation aimed at reusing existing computations. Key symbols: `NaryReassociatePass`, old-PM glue `runImpl`, extensive helpers for binary ops, GEPs, min/max, and SCEV-based lookup map `SeenExprs`. Dependencies: `ScalarEvolution`, `DominatorTree`, `TargetLibraryInfo`, `TargetTransformInfo`, assumption cache. Integration: complements classic reassociation by using dominance and existing-expression reuse rather than rank-only canonicalization. Risks/study notes: correctness depends on SCEV equivalence and sign-extension details for GEPs; multiple iterations are explicitly part of the design.

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/NewGVN.h`
Purpose: declares the newer GVN pass interface. Key symbols: `NewGVNPass`, `run(Function&, AnalysisManager<Function>&)`. Dependencies: function PM. Integration: alternative GVN implementation with deliberately small public surface. Risks/study notes: header provides no tuning knobs, so pipeline-level choice between classic GVN and NewGVN is the main visible control.

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/PartiallyInlineLibCalls.h`
Purpose: declares partial inlining of fast libc paths. Key symbols: `PartiallyInlineLibCallsPass`, `run`. Dependencies: function PM. Integration: library-call optimization pass that exposes cheaper inline fast paths to later optimizers. Risks/study notes: profitability and libc-target knowledge are hidden; may be sensitive to `TargetLibraryInfo` internally.

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/PlaceSafepoints.h`
Purpose: declares GC safepoint placement pass. Key symbols: `PlaceSafepointsPass`, `run`, `runImpl(Function&, const TargetLibraryInfo&)`, `cleanup`. Dependencies: function PM and `TargetLibraryInfo`. Integration: inserts parseable call safepoints and polling safepoints ahead of `RewriteStatepointsForGC`. Risks/study notes: comments define important GC/runtime semantics; this pass establishes IR structure relied on by later GC lowering.

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/Reassociate.h`
Purpose: declares classic reassociation pass and its internal ranking/pair-map structures. Key symbols: namespace `reassociate` types (`ValueEntry`, `Factor`), `ReassociatePass`, rank maps, redo worklist, pair maps, many helpers for add/xor/mul optimization and expression tree rewriting. Dependencies: postorder traversal, IR building, overflow tracking, weak handles. Integration: foundational scalar canonicalization pass used to improve const-prop, GCSE, LICM, PRE, etc. Risks/study notes: ranking strategy is explicitly exposed in comments; mutable pair maps and redo queues suggest iterative behavior sensitive to instruction deletion order.

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/Reg2Mem.h`
Purpose: declares register-to-memory demotion pass. Key symbols: `RegToMemPass`, `run`. Dependencies: function PM. Integration: inverse-style utility relative to mem2reg, useful for CFG hacking/debugging/transforms that prefer allocas. Risks/study notes: intentionally de-optimizing; pipeline placement should be limited.

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/RewriteStatepointsForGC.h`
Purpose: declares pass making GC relocations explicit via statepoint rewriting. Key symbols: `RewriteStatepointsForGC`, module `run`, function helper `runOnFunction(Function&, DominatorTree&, TargetTransformInfo&, const TargetLibraryInfo&)`. Dependencies: module/function analyses, GC/statepoint ecosystem. Integration: follows safepoint placement to rewrite calls/invokes into GC-aware forms with explicit relocation semantics. Risks/study notes: comments frame this as semantic rewriting for GC correctness, not a normal optimization.

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/SCCP.h`
Purpose: declares sparse conditional constant propagation. Key symbols: `SCCPPass`, `LLVM_ABI run`. Dependencies: function PM. Integration: function-level solver-based pass for constant values and dead blocks. Risks/study notes: no tuning surface; comments describe optimistic lattice assumptions that can strongly reshape CFG.

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/SROA.h`
Purpose: declares scalar replacement of aggregates. Key symbols: `SROAOptions` enum, `SROAPass(SROAOptions PreserveCFG)`, `printPipeline`, `run`. Dependencies: function PM. Integration: major canonicalization/SSA-forming pass with explicit choice whether CFG may be modified. Risks/study notes: `PreserveCFG` is a strong contract and affects how aggressively the pass can rewrite.

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/ScalarizeMaskedMemIntrin.h`
Purpose: declares pass scalarizing masked memory intrinsics when unsupported. Key symbols: `ScalarizeMaskedMemIntrinPass`, `run`. Dependencies: function PM. Integration: fallback lowering from vector masked ops to scalar control flow. Risks/study notes: may expand IR substantially; target support detection is external to this interface.

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/Scalarizer.h`
Purpose: declares vector-to-scalar (or smaller-vector) lowering pass and legacy factory. Key symbols: `ScalarizerPassOptions` (`ScalarizeMinBits`, `ScalarizeVariableInsertExtract`, `ScalarizeLoadStore`), `ScalarizerPass`, setters, `createScalarizerPass`. Dependencies: function PM and legacy `FunctionPass`. Integration: configurable scalarization utility for non-vector targets or revectorization workflows. Risks/study notes: options materially affect IR explosion and alias-analysis pressure; comments explicitly warn on load/store scalarization.

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/SeparateConstOffsetFromGEP.h`
Purpose: declares pass separating constant offsets from GEPs. Key symbols: `SeparateConstOffsetFromGEPPass(bool LowerGEP)`, stored `LowerGEP`, `printPipeline`, `run`. Dependencies: function PM. Integration: address-calculation canonicalization to improve CSE/target addressing. Risks/study notes: optional `LowerGEP` changes how aggressively GEP structure is broken down.

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/SimpleLoopUnswitch.h`
Purpose: declares simple loop unswitching and rerun marker analysis. Key symbols: `SimpleLoopUnswitchPass(bool NonTrivial, bool Trivial)`, `ShouldRunExtraSimpleLoopUnswitch` analysis key, `printPipeline`. Dependencies: loop analysis manager, loop pass manager, extra-pass infrastructure. Integration: loop transform handling trivial/nontrivial and full/partial unswitching; marker analysis coordinates repeated execution. Risks/study notes: comments explicitly warn about exponential code growth; constructor flags control aggressiveness.

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/SimplifyCFG.h`
Purpose: declares the main CFG simplification/canonicalization pass. Key symbols: `SimplifyCFGPass`, default and option-taking constructors, stored `SimplifyCFGOptions`, `printPipeline`, `LLVM_ABI run`. Dependencies: function PM, `SimplifyCFGOptions`. Integration: foundational scalar pass; default constructor targets canonical IR rather than maximal optimization. Risks/study notes: option selection changes the canonicality-vs-profitability balance and therefore downstream analysis friendliness.

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/Sink.h`
Purpose: declares generic code-sinking pass. Key symbols: `SinkingPass`, `run`. Dependencies: function PM. Integration: CFG optimization moving computations into successors to avoid unnecessary execution. Risks/study notes: broad transform with no public policy knobs.

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/SpeculativeExecution.h`
Purpose: declares aggressive speculative hoisting pass. Key symbols: `SpeculativeExecutionPass(bool OnlyIfDivergentTarget)`, `printPipeline`, old-PM glue `runImpl`, helpers `runOnBasicBlock`/`considerHoistingFromTo`, stored `TTI`. Dependencies: function PM and target transform info. Integration: GPU/divergence-oriented speculation pass that is more aggressive than SimplifyCFG’s local speculation. Risks/study notes: enabling only on divergent targets is a visible correctness/profitability control; later sink/cleanup passes are assumed.

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/StraightLineStrengthReduce.h`
Purpose: declares straight-line strength-reduction pass. Key symbols: `StraightLineStrengthReducePass`, `run`. Dependencies: function PM. Integration: non-loop arithmetic/address simplification. Risks/study notes: narrow pass, no exposed controls.

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/StructurizeCFG.h`
Purpose: declares CFG structurization pass. Key symbols: `StructurizeCFGPass(bool SkipUniformRegions)`, `printPipeline`, `run`, stored `SkipUniformRegions`. Dependencies: function PM. Integration: removes irreducible control flow, especially relevant for structured-control backends. Risks/study notes: skipping uniform regions is the only visible policy lever and likely affects code size/shape.

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/TailRecursionElimination.h`
Purpose: declares tail-call/tail-recursion elimination. Key symbols: `TailCallElimPass(bool UpdateFunctionEntryCount)`, stored flag, `run`. Dependencies: function PM. Integration: converts self-tail recursion into loops and marks eligible tail calls. Risks/study notes: `UpdateFunctionEntryCount` ties this optimization to profile/accounting correctness.

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/WarnMissedTransforms.h`
Purpose: declares warning pass for missed forced transforms. Key symbols: `WarnMissedTransformationsPass`, `run`. Dependencies: function PM. Integration: diagnostics/enforcement utility in pipelines that honor forced attributes/metadata. Risks/study notes: no visible config; usefulness depends on how “forced” requests are represented elsewhere.

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils.h`
Purpose: umbrella legacy-pass utility factory header. Key symbols: factories and IDs for `LowerInvoke`, `LowerSwitch`, entry/exit instrumentation, `BreakCriticalEdges`, `LCSSA`, mem2reg/reg2mem, `LoopSimplify`, `UnifyLoopExits`, `FixIrreducible`, `CanonicalizeFreezeInLoops`, `LowerGlobalDtorsLegacy`, `StripConvergenceIntrinsics`. Dependencies: legacy `ModulePass`/`FunctionPass`/`Pass`. Integration: central legacy API for common utility transforms used by many pipelines. Risks/study notes: pass IDs here are part of old-PM integration contracts; comments document required-analysis relationships such as critical-edge breaking and loop simplify.

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/AMDGPUEmitPrintf.h`
Purpose: declares AMDGPU-specific lowering helper for `printf`. Key symbols: `emitAMDGPUPrintfCall(IRBuilder<>&, ArrayRef<Value*>, bool isBuffered) -> Value*`. Dependencies: `IRBuilder`, LLVM ABI annotation. Integration: utility, not a pass, for transforming device-side `printf` into AMDGPU library calls. Risks/study notes: target/runtime ABI is external and important; `isBuffered` is the only visible policy switch.
