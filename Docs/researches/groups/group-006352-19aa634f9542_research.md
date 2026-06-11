## `sources/llvm-project/llvm/lib/IR/Metadata.cpp`
Purpose: core implementation of LLVM IR metadata objects, metadata/value bridging, attachment storage, and metadata merge/normalization helpers. Important symbols: `MetadataAsValue`, `ValueAsMetadata`, `MetadataTracking`, `ReplaceableMetadataImpl`, `MDString`, `MDNode`, `NamedMDNode`, and `Value`/`Instruction` metadata APIs; notable configuration hooks are `ProfcheckDisableMetadataFixes` and special handling of `MD_dbg`/`MD_DIAssignID`.
Dependencies/integration: tightly coupled to `LLVMContextImpl` stores, debug-info classes, `MDBuilder`, profile metadata utilities, and `Metadata.def`-driven subclass dispatch. Risks/study notes: many paths depend on RAUW ordering, unresolved-node state, and uniquing collisions; debug metadata salvage, `DIArgList`, self-references, and attachment recycling are the fragile areas to trace first.

## `sources/llvm-project/llvm/lib/IR/MetadataImpl.h`
Purpose: private helpers backing metadata uniquing/storage. Important symbols: `getUniqued()` and `MDNode::storeImpl()` overloads that decide `Uniqued` vs `Distinct` vs `Temporary` insertion behavior.
Dependencies/integration: used by `Metadata.cpp` implementations and generic `DenseSet`-based uniquing stores in `LLVMContextImpl`. Risks/study notes: tiny file, but it encodes the policy boundary for when nodes enter context-global stores versus staying temporary.

## `sources/llvm-project/llvm/lib/IR/Module.cpp`
Purpose: implementation of `Module` ownership, symbol/metadata tables, materialization, module flags, and convenience lookup/creation APIs for globals/functions/comdats. Important symbols: `getOrInsertFunction`, `getOrInsertGlobal`, named metadata and module flag helpers, materializer hooks, intrinsic name uniquing, and many ABI/codegen-related module-flag accessors (`PIC`, `PIE`, code model, SDK version, stack protector knobs, CFG, unwind mode).
Dependencies/integration: central IR container tied to `LLVMContext`, `ValueSymbolTable`, `GVMaterializer`, debug metadata, profile summaries, and target/codegen enums. Risks/study notes: module flag semantics are merge-policy sensitive, move-assignment must repair parent pointers for named metadata, and lazy materialization means some queries intentionally delegate to `Materializer`.

## `sources/llvm-project/llvm/lib/IR/ModuleSummaryIndex.cpp`
Purpose: implements ThinLTO/module-summary index behavior, index flags, attribute propagation, importability checks, SCC dumping, and DOT export. Important symbols/configuration: CLI opts `always-rename-promoted-locals`, `propagate-attrs`, `import-constants-with-refs`; methods such as `propagateAttributes`, `canImportGlobalVar`, `getFlags/setFlags`, and `exportToDot`.
Dependencies/integration: operates on `ValueInfo`, `FunctionSummary`, `GlobalVarSummary`, alias summaries, preserved-symbol sets, and SCC iteration for combined-index workflows. Risks/study notes: readonly/writeonly/DSOLocal propagation is conservative and GUID-collision aware; DOT emission duplicates edges for multi-definition/linkonce cases by design.

## `sources/llvm-project/llvm/lib/IR/NVVMIntrinsicUtils.cpp`
Purpose: stringification helpers for NVVM intrinsic immediate arguments. Important symbols: `printTcgen05MMAKind`, `printTcgen05CollectorUsageOp`, and `printTensormap*` printers mapping enum-valued `ConstantInt` operands to textual mnemonics.
Dependencies/integration: depends on NVVM enum declarations from the corresponding header and emits to `raw_ostream` for assembly/diagnostic style output. Risks/study notes: several functions silently do nothing on invalid values, but some use `llvm_unreachable`; callers must ensure verifier-level validity.

## `sources/llvm-project/llvm/lib/IR/Operator.cpp`
Purpose: out-of-line logic for generic operator/property queries and GEP offset analysis. Important symbols: `Operator::hasPoisonGeneratingFlags/Annotations`, `GEPOperator` source/result type and offset accumulation helpers, `FastMathFlags::print`, and `FPMathOperator::getFastMathFlagsImpl`.
Dependencies/integration: relies on opcode-class casts, `DataLayout`, GEP iterators, intrinsic IDs, and constant/int range math. Risks/study notes: GEP offset helpers intentionally bail on scalable types and many non-constant cases; poison-generation logic encodes semantic subtleties passes must respect when transforming flagged instructions.

## `sources/llvm-project/llvm/lib/IR/OptBisect.cpp`
Purpose: global optimization bisect/disable gate implementation for legacy IR passes. Important symbols/configuration: hidden CLI opts `-opt-bisect-limit`, `-opt-bisect`, `-opt-bisect-verbose`, `-opt-disable`; `OptBisect::shouldRunPass` increments pass sequence numbers and checks interval membership plus disabled-pass names.
Dependencies/integration: hooked through `getGlobalPassGate()` and consumed by pass skipping logic in pass infrastructure. Risks/study notes: bisect numbering is global and order-sensitive; `-opt-disable` also enables the gate even when no bisect intervals are set.

## `sources/llvm-project/llvm/lib/IR/Pass.cpp`
Purpose: core legacy pass base-class implementation, pass naming/lookup, skip logic, and `AnalysisUsage` helpers. Important symbols: `ModulePass::skipModule`, `FunctionPass::skipFunction`, `Pass::getPassName/getPassArgument/createPass`, `AnalysisUsage::setPreservesCFG`, and debug-only `to_string(ThinOrFullLTOPhase)`.
Dependencies/integration: depends on `PassRegistry`, `OptBisect`, IR printing passes, and legacy analysis resolver machinery. Risks/study notes: skipping combines opt-bisect gating with `Function::hasOptNone`; analysis preservation here is registration-driven, so misregistered CFG-only passes affect `setPreservesCFG()` results.

## `sources/llvm-project/llvm/lib/IR/PassInstrumentation.cpp`
Purpose: implements pass-instrumentation name mapping and “special pass” classification for the new pass manager. Important symbols: `PassInstrumentationCallbacks::addClassToPassName/getPassNameForClassName`, `PassInstrumentationAnalysis::Key`, and `isSpecialPass`.
Dependencies/integration: uses `Any` type IDs for `Module`, `Function`, and `Loop`, and is consumed by pass timing / instrumentation callbacks. Risks/study notes: class-to-pass-name callbacks are lazily drained on first lookup, so registration order matters if clients expect names to exist eagerly.

## `sources/llvm-project/llvm/lib/IR/PassManager.cpp`
Purpose: new pass manager core IR-unit glue for module/function analysis proxies and module-to-function pass adaptation. Important symbols: explicit template instantiations, `FunctionAnalysisManagerModuleProxy::Result::invalidate`, `ModuleToFunctionPassAdaptor::run/printPipeline`, and stack-trace IR printers.
Dependencies/integration: bridges `ModuleAnalysisManager`, `FunctionAnalysisManager`, `PassInstrumentationAnalysis`, and preserved-analysis sets. Risks/study notes: proxy invalidation is subtle around deleted functions and deferred outer-analysis invalidations; `EagerlyInvalidate` changes per-function preservation semantics materially.

## `sources/llvm-project/llvm/lib/IR/PassRegistry.cpp`
Purpose: thread-safe registry for legacy pass metadata and listener notification. Important symbols: singleton `PassRegistry::getPassRegistry`, `registerPass`, `getPassInfo` overloads, listener add/remove, and enumeration.
Dependencies/integration: used by pass creation, pass-name parsing, and analysis preservation registration. Risks/study notes: registration asserts on duplicate type-info keys; argument-string map is overwritten directly, so pass-argument uniqueness is effectively assumed.

## `sources/llvm-project/llvm/lib/IR/PassTimingInfo.cpp`
Purpose: timing infrastructure for both legacy and new pass managers behind `-time-passes`. Important symbols/configuration: globals `TimePassesIsEnabled`/`TimePassesPerRun`, legacy `PassTimingInfo`, `getPassTimer`, `reportAndResetTimings`, and new-PM `TimePassesHandler` timer-stack/callback logic.
Dependencies/integration: ties into `PassInstrumentationCallbacks`, `TimerGroup`, `ManagedStatic`, and pass IDs/names from registry info. Risks/study notes: nested pass/analysis timing is handled by stopping and restarting parent timers; ignore-list filtering for special passes affects what appears in reports.

## `sources/llvm-project/llvm/lib/IR/PatternMatch.cpp`
Purpose: out-of-line helper for aggregate undef/poison-style matching. Important symbols: `PatternMatch::undef_match::checkAggregate`, which walks nested `ConstantAggregate` operands using a seen set/worklist.
Dependencies/integration: supports the header-only pattern matcher library while avoiding code bloat for this traversal. Risks/study notes: matcher accepts nested aggregates only if every leaf is `UndefValue` or another aggregate satisfying the same rule; cycles are guarded by `Seen`.

## `sources/llvm-project/llvm/lib/IR/PrintPasses.cpp`
Purpose: hidden CLI plumbing for printing IR before/after passes and for changed-IR diff workflows. Important symbols/configuration: `-print-before`, `-print-after`, `-print-before-all`, `-print-after-all`, `-print-changed`, `-filter-passes`, `-filter-print-funcs`, temp-file helpers, and `doSystemDiff`.
Dependencies/integration: used by pass instrumentation / print pipelines, shells out to system `diff`, and temporarily disables the I/O sandbox for that call. Risks/study notes: filter-name sets are cached in static `unordered_set`s, and diff-mode behavior depends on external `diff` availability plus temp-file cleanup succeeding.

## `sources/llvm-project/llvm/lib/IR/ProfDataUtils.cpp`
Purpose: utility layer for `MD_prof` metadata creation, recognition, extraction, scaling, and unknown-profile markers. Important symbols/configuration: `MDProfLabels`, `ElideAllZeroBranchWeights`, `isBranchWeightMD`, `getBranchWeightOffset`, `extractProfTotalWeight`, `setBranchWeights`, `scaleProfData`, and `applyProfMetadataIfEnabled`; gated partly by `ProfcheckDisableMetadataFixes`.
Dependencies/integration: consumed by instruction/profile passes and by metadata merging code in `Metadata.cpp`; uses `MDBuilder`, `ConstantInt`, and `Function` entry-count metadata. Risks/study notes: metadata layout is string-tagged rather than enum-tagged, so operand conventions are critical; count-scaling uses wide `APInt` math to avoid overflow but only for supported metadata shapes.

## `sources/llvm-project/llvm/lib/IR/ProfileSummary.cpp`
Purpose: converts `ProfileSummary` objects to/from metadata tuples and prints summary text. Important symbols: overloaded `getKeyValMD`, `getDetailedSummaryMD`, `ProfileSummary::getMD`, `getFromMD`, `printSummary`, and `printDetailedSummary`.
Dependencies/integration: relies on `MDTuple`, `MDString`, constant metadata, and profile-summary enums/kinds shared with module flags and profile consumers. Risks/study notes: parser is strict about tuple shape/order, with only `IsPartialProfile` and `PartialProfileRatio` treated as optional fields.

## `sources/llvm-project/llvm/lib/IR/PseudoProbe.cpp`
Purpose: helper routines for extracting and updating pseudo-probe information encoded either in `PseudoProbeInst` operands or in call-site debug discriminators. Important symbols: `extractProbe`, internal discriminator decoders, and `setProbeDistributionFactor`.
Dependencies/integration: bridges pseudo-probe intrinsics, `DILocation` discriminator packing helpers, `IRBuilder`, and non-intrinsic `CallBase` debug locs. Risks/study notes: only non-intrinsic calls are treated as discriminator-encoded probes; factor updates round through fixed-width integer encodings, so precision is intentionally lossy.

## `sources/llvm-project/llvm/lib/IR/ReplaceConstant.cpp`
Purpose: utility to expand constant expressions/aggregates into explicit instructions at use sites. Important symbols: `convertUsersOfConstantsToInstructions`, `isExpandableUser`, and `expandUser`, with special cases for `ConstantExpr`, struct/array aggregates via `InsertValueInst`, and vectors via `InsertElementInst`.
Dependencies/integration: used by transforms needing instruction form instead of constant users; interacts with dominance by choosing insertion points per instruction/phi incoming block. Risks/study notes: caching expanded instructions per `(Constant*, BasicBlock*)` avoids duplicating expansions within a block, especially for PHIs, but new instructions are recursively added back to the worklist.

## `sources/llvm-project/llvm/lib/IR/RuntimeLibcalls.cpp`
Purpose: target-sensitive description of runtime libcalls, availability, names, calling conventions, and synthesized LLVM function types/attributes. Important symbols/configuration: `RuntimeLibcallsInfo` constructors, vector-library enablement (`SLEEFGNUABI`, `ArmPL`, `AMDLIBM`), `getFunctionTy`, `hasVectorMaskArgument`, `isAAPCS_ABI`, and `darwinHasExp10`.
Dependencies/integration: generated tables from `RuntimeLibcalls.inc`, `Triple`, `DataLayout`, `ARMTargetParser`, module target triple, and attribute construction APIs. Risks/study notes: this is ABI-critical code; function signatures/attrs vary by target and libcall implementation, and unsupported combinations return empty `{}` rather than asserting.

## `sources/llvm-project/llvm/lib/IR/SSAContext.cpp`
Purpose: LLVM IR specialization of generic SSA context utilities for analyses operating over definitions, terminators, intrinsics, and printable entities. Important symbols: `appendBlockDefs`, `appendBlockTerms`, `getDefBlock`, `isConstantOrUndefValuePhi`, `isAlwaysUniform`, `getIntrinsicID`, and `print`/`printAsOperand` overloads.
Dependencies/integration: used by generic SSA algorithms, `ModuleSlotTracker`, and core IR classes like `BasicBlock`, `Instruction`, and `CallBase`. Risks/study notes: block definitions stop at the terminator by design, and unnamed basic blocks are printed via slot tracking, so output stability depends on module/function slot assignment.
