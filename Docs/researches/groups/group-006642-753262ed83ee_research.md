## `sources/llvm-project/llvm/lib/Transforms/CFGuard/CFGuard.cpp`
- Purpose: function pass that instruments indirect calls on Windows with Microsoft Control Flow Guard. It supports two lowering modes: explicit pre-call validation via `__guard_check_icall_fptr`, or dispatch through `__guard_dispatch_icall_fptr`.
- Important symbols: `CFGuardImpl`, `insertCFGuardCheck`, `insertCFGuardDispatch`, `doInitialization`, `runOnFunction`; constants `GuardCheckFunctionName` and `GuardDispatchFunctionName`; helpers `llvm::isCFGuardCall` and `llvm::isCFGuardFunction`.
- Configuration: enabled only when `Module::getControlFlowGuardMode()` returns `Enabled`. `cfguard-mechanism` module flag can force check or dispatch; otherwise x86_64 defaults to dispatch and other architectures default to check.
- Dependencies: LLVM IR building/manipulation APIs, `CallingConv::CFGuard_Check`, module flags, target triple inspection, operand bundles. Dispatch mode depends on cloning `CallBase` with bundles preserved; check mode preserves `funclet` bundles manually.
- Integration role: part of the transform pipeline for Windows codegen hardening. It rewrites only indirect `CallBase`s without `guard_nocf`. Dispatch mode replaces the original call/invoke entirely; check mode inserts an extra validating call before the original indirect call.
- Risks: `insertCFGuardDispatch` asserts only `CallInst` or `InvokeInst`, while `runOnFunction` collects all `CallBase`s including `CallBr`; dispatch mode would therefore assert on indirect `callbr`. Check mode explicitly handles `callbr` by inserting a normal `CallInst`. Also note `CFGuardCounter` increments during collection rather than after successful rewrite.
- Study notes: `isCFGuardCall` detects either calling-convention based check calls or the `cfguardtarget` operand bundle used by dispatch mode. `getOrInsertGlobal` sets the guard function-pointer globals as `ExternalLinkage` and `DSOLocal`, matching loader-populated Windows guard slots.

## `sources/llvm-project/llvm/lib/Transforms/CFGuard/CMakeLists.txt`
- Purpose: builds the `LLVMCFGuard` component library from `CFGuard.cpp`.
- Important configuration: additional headers resolved from `llvm/Transforms`; depends on generated intrinsics (`intrinsics_gen`); links against `Core`, `Support`, and `TargetParser`.
- Integration role: registers CFGuard as its own transform library under `llvm/lib/Transforms`.
- Risks: link dependencies are intentionally narrow; if future CFGuard logic starts using analysis utilities or transform helpers, this file must be kept in sync.
- Study notes: this is the build-system entry that makes the pass available to the rest of LLVM.

## `sources/llvm-project/llvm/lib/Transforms/CMakeLists.txt`
- Purpose: top-level transform library directory wiring.
- Important configuration: `add_subdirectory(CFGuard)` and `add_subdirectory(Coroutines)` include these transform families in the LLVM build.
- Integration role: placement shows CFGuard and Coroutines are peer transform subsystems alongside `IPO`, `Scalar`, `Vectorize`, etc.
- Risks: ordering can matter for build organization but this file itself does not encode pass pipeline order.
- Study notes: useful as a navigation root for how LLVM’s transform libraries are physically partitioned.

## `sources/llvm-project/llvm/lib/Transforms/Coroutines/CMakeLists.txt`
- Purpose: builds the `LLVMCoroutines` component library from the coroutine transform implementation set.
- Important configuration: sources include early lowering, cleanup, split, frame construction, elision, annotation-driven elision, spill/materialization helpers, and suspend-crossing analysis. Depends on `intrinsics_gen` and `LLVMAnalysis`. Links `Analysis`, `Core`, `IPO`, `Scalar`, `Support`, `TransformUtils`, `TargetParser`.
- Integration role: groups the full coroutine lowering stack into one component consumed by pass registration and pipelines.
- Risks: the library spans CGSCC, module, and function passes; dependency drift here would break build/linking quickly.
- Study notes: file list is a good high-level roadmap of the coroutine lowering phases.

## `sources/llvm-project/llvm/lib/Transforms/Coroutines/CoroAnnotationElide.cpp`
- Purpose: rewrites calls marked `coro_elide_safe` to invoke a `.noalloc` coroutine ramp variant, allocating the callee frame directly in the caller and then inlining the new call.
- Important symbols: `CoroAnnotationElidePass::run`, helpers `getFirstNonAllocaInTheEntryBlock`, `allocateFrameInCaller`, `processCall`; tuning flag `-coro-elide-branch-ratio`.
- Configuration/heuristics: only considers callees that have a sibling function named `<callee>.noalloc`. Requires caller to be a presplit coroutine and callsite to have `Attribute::CoroElideSafe`. Uses `BlockFrequencyAnalysis` and `CoroElideBranchRatio` to reject cold callsites.
- Dependencies: CGSCC infrastructure, `LazyCallGraph`, `CallGraphUpdater`, `InlineFunction`, `OptimizationRemarkEmitter`, block-frequency analysis.
- Integration role: opportunistic caller-side coroutine allocation elision layered on top of split-generated `.noalloc` variants from switch ABI lowering.
- Risks: `processCall` creates a new call/invoke, copies call-site metadata manually, then relies on inlining to make the transformation stick; on inline failure it rolls back the call replacement but leaves the caller-frame alloca in place. The copy of bundle op info is low-level and worth auditing if bundle representation changes.
- Study notes: frame size/alignment are read from the final parameter attributes of `.noalloc`, so correctness depends on `CoroSplit` attaching dereferenceable/align metadata there.

## `sources/llvm-project/llvm/lib/Transforms/Coroutines/CoroCleanup.cpp`
- Purpose: late module pass that erases or lowers leftover coroutine intrinsics after main coroutine transformations.
- Important symbols: `Lowerer::lower`, `lowerCoroNoop`, `lowerSubFn`, `NoopCoroElider`, `declaresCoroCleanupIntrinsics`, `CoroCleanupPass::run`.
- Behavior: replaces many intrinsics with constants or passthrough operands (`coro_begin`, `coro_free`, `coro_alloc`, `coro_id*`, `coro_async_resume`). `coro_noop` is lowered to a lazily-created constant frame holding an internal fastcc no-op resume/destroy function, and resume/destroy uses of that noop frame are aggressively erased.
- Dependencies: `CoroInternal.h`, `PtrUseVisitor`, debug info builder, `SimplifyCFGPass`, dead-instruction deletion helpers.
- Integration role: cleanup/finalization stage after splitting/lowering, removing coroutine-specific IR constructs before general backend/codegen.
- Risks: `coro_async_size_replace` mutates constants by replacing uses of a target constant struct with a newly built struct when size mismatches; this is subtle constant-graph surgery. `NoopCoroElider` rewrites invokes into branches and updates EH predecessors, so malformed EH CFG would be fragile here.
- Study notes: the pass runs `SimplifyCFG` only on functions that changed, and invalidates function analyses manually before doing so.

## `sources/llvm-project/llvm/lib/Transforms/Coroutines/CoroCloner.h`
- Purpose: declares the cloning helpers used to split a normalized coroutine into resume/unwind/cleanup/continuation functions.
- Important symbols: `coro::CloneKind`, `BaseCloner`, `SwitchCloner`, `createClone`, `replaceEntryBlock`, `deriveNewFramePointer`, `replaceCoroSuspends`, `replaceCoroEnds`, `salvageDebugInfo`, `handleFinalSuspend`.
- Dependencies: coroutine ABI/shape/instruction abstractions, `IRBuilder`, `ValueToValueMapTy`, `TargetTransformInfo`, `TimeTraceScope`.
- Integration role: abstraction boundary between shape/frame analysis and actual function outlining. `BaseCloner` handles common cloning/remapping mechanics; `SwitchCloner` specializes switch ABI behavior.
- Risks: stateful members like `VMap`, `NewFramePtr`, and `ActiveSuspend` are central to correctness; mismatched ABI assumptions would surface late. `isSwitchDestroyFunction` encodes behavior branches by enum and must stay consistent with clone kinds used by `CoroSplit`.
- Study notes: header shows the split architecture cleanly: common cloning logic plus ABI-specific entry/exit handling.

## `sources/llvm-project/llvm/lib/Transforms/Coroutines/CoroConditionalWrapper.cpp`
- Purpose: lightweight module-pass wrapper that only runs an embedded pass manager when the module declares any coroutine intrinsic.
- Important symbols: `CoroConditionalWrapper::run`, `printPipeline`.
- Dependencies: `coro::declaresAnyIntrinsic`.
- Integration role: pipeline convenience wrapper to avoid paying coroutine-pass costs on modules with no coroutine IR.
- Risks: gate only checks non-overloaded coroutine intrinsics declared in the module, so behavior depends on what `declaresAnyIntrinsic` considers visible.
- Study notes: printed pipeline name is `coro-cond(...)`, which is how this wrapper appears in textual pass pipelines.

## `sources/llvm-project/llvm/lib/Transforms/Coroutines/CoroEarly.cpp`
- Purpose: early module pass that lowers or normalizes selected coroutine intrinsics before frame construction and splitting.
- Important symbols: `Lowerer::lowerEarlyIntrinsics`, `lowerResumeOrDestroy`, `lowerCoroPromise`, `lowerCoroDone`, `setCannotDuplicate`, `declaresCoroEarlyIntrinsics`.
- Behavior: rewrites `coro.resume`/`coro.destroy` into indirect calls via `coro.subfn.addr`; lowers `coro.promise` to a fixed pointer offset based on a mock frame prefix; lowers `coro.done` into a null-check of the frame’s resume slot; marks sensitive intrinsics `NoDuplicate`; patches `coro_free` token operands to reference the real `coro.id`; removes `noalias` from args if any suspend exists.
- Dependencies: `CoroInternal.h`, coroutine shape/instruction classes, IR builders.
- Integration role: canonicalization stage that prepares coroutine IR for later splitting and devirtualization-sensitive transforms.
- Risks: `lowerCoroPromise` hardcodes the conceptual frame prefix as two function pointers plus aligned promise; if ABI header layout changes, this logic must stay aligned. `report_fatal_error` on multiple `coro.begin`s enforces strict frontend invariants.
- Study notes: this pass is where presplit-coroutine state is established for retcon/async IDs and where switch ABI pre-split IDs get `setCoroutineSelf()`.

## `sources/llvm-project/llvm/lib/Transforms/Coroutines/CoroElide.cpp`
- Purpose: function pass that elides heap allocation of post-split coroutine frames when lifetime/escape analysis proves stack allocation is safe.
- Important symbols: `FunctionElideInfo`, `CoroIdElider`, `lifetimeEligibleForElide`, `canCoroBeginEscape`, `elideHeapAllocations`, `attemptElide`; statistic `NumOfCoroElided`.
- Behavior: scans post-split `coro.id`s in a function, devirtualizes `coro.subfn.addr` to constants from the `coro.info` resumer array, decides whether cleanup can replace destroy, and if eligible suppresses `coro.alloc`, creates an entry-block alloca for the frame, replaces `coro.begin`, and removes tail-call markings that would become invalid with stack-resident frame storage.
- Dependencies: alias analysis, dominator tree, optimization remarks, instruction simplification, debug-only log file support.
- Integration role: caller-side optimization after `CoroSplit` has produced split subfunctions and populated `coro.info`.
- Risks: lifetime proof is intentionally conservative and path-insensitive in places. It special-cases switches produced by `coro.suspend`; unusual CFG shapes or non-direct `coro.subfn.addr` uses reduce optimization or could expose hidden assumptions. `getFrameLayout` depends on resume function parameter attributes being present.
- Study notes: important distinction from annotation elision: this pass operates on already post-split IR and can change destroy target to cleanup even when full frame elision is not possible.

## `sources/llvm-project/llvm/lib/Transforms/Coroutines/CoroFrame.cpp`
- Purpose: core coroutine-frame construction and spill/reload machinery. It discovers suspend-crossing values, lays out the frame, rewrites uses to frame accesses, and synthesizes coroutine-frame debug info.
- Important symbols: `FrameDataInfo`, `FrameTypeBuilder`, `buildFrameLayout`, `insertSpills`, `buildFrameDebugInfo`, `normalizeCoroutine`, `BaseABI::buildCoroutineFrame`, plus numerous helpers for PHI rewriting, swifterror elimination, lifetime sinking, and alias recreation.
- Layout logic: frame includes ABI-specific header fields, promise storage, suspend index, allocas, and spilled SSA values. `FrameTypeBuilder` supports optimized field packing and dynamic-alignment padding when frame alignment caps spill alignment.
- Dependencies: `StackLifetime`, `OptimizedStructLayout`, dominator tree, debug info APIs, materialization/spill utilities, suspend-crossing analysis, CFG utilities, mem2reg.
- Integration role: this is the structural heart of coroutine lowering. Later split and cleanup passes rely on `Shape.FramePtr`, `FrameSize`, `FrameAlign`, per-field offsets, and normalized CFG produced here.
- Risks: very assumption-dense. Examples: special handling for switch-ABI promise placement, manual PHI/EH CFG rewriting, heuristics around lifetime marker sinking, and debug-info salvage through load/store chains. Bugs here would likely surface as miscompiles rather than simple pass failures.
- Study notes: a few especially important subtopics to trace are `rewritePHIs` for suspend-crossing normalization, `insertSpills` for value remapping, and `buildFrameDebugInfo` for C++-only artificial `__coro_frame` exposure.

## `sources/llvm-project/llvm/lib/Transforms/Coroutines/CoroInternal.h`
- Purpose: internal declarations shared across coroutine transform implementation files.
- Important symbols: intrinsic/query helpers `isSuspendBlock`, `declaresAnyIntrinsic`, `declaresIntrinsics`, memory helpers `elideCoroFree`, `suppressCoroAllocs`, debug helper `salvageDebugInfo`, utility base `LowererBase`, plus `normalizeCoroutine` and `createMustTailCall`.
- Dependencies: `TargetTransformInfo`, `IRBuilder`, coroutine instruction and shape abstractions.
- Integration role: defines the small internal API surface tying together early lowering, frame building, split, cleanup, and support utilities.
- Risks: because this is internal-only glue, declaration/definition drift across the coroutine sources would break compilation quickly.
- Study notes: useful as a dependency map; many higher-level coroutine files only expose their relationship through these declarations.

## `sources/llvm-project/llvm/lib/Transforms/Coroutines/CoroSplit.cpp`
- Purpose: main CGSCC coroutine-splitting pass. It converts a normalized coroutine into state-machine pieces, creates resume/destroy/cleanup or continuation functions, updates call graph state, and optionally creates `.noalloc` switch-ABI ramp variants.
- Important symbols: `lowerAwaitSuspend`, `replaceCoroEnd*`, `BaseCloner` method definitions, `SwitchCoroutineSplitter`, `createResumeEntryBlock`, `updateCoroFrame`, `setCoroInfo`, `doSplitCoroutine`, `updateCallGraphAfterCoroutineSplit`, `CoroSplitPass::run`.
- ABI handling: switch ABI gets `.resume`, `.destroy`, `.cleanup`, plus optional `.noalloc`; async and retcon ABIs get one continuation clone per suspend point. Final-suspend handling, swifterror replacement, and frame-pointer derivation are ABI-specific.
- Dependencies: extensive use of `CoroInternal`, `CoroCloner`, call graph and CGSCC update helpers, TTI, inliner utilities, verifier, debug info, CFG rewrites.
- Integration role: orchestrator pass that sits after coroutine normalization/frame construction and before later optimization of split pieces. It also rewrites `llvm.coro.prepare.retcon/async` users and requeues affected SCCs.
- Risks: this file encodes many invariants relied on by the rest of coroutine lowering: final suspend must be last, frame header layout, suspend simplification safety via call scanning, `.noalloc` attribute propagation, and delicate call-graph updates. Errors here can break optimization pipelines as well as IR correctness.
- Study notes: trace the end-to-end order in `doSplitCoroutine`: lower await suspends, simplify suspends, normalize CFG/IR, build frame, replace size/alignment intrinsics, split or no-suspend-handle, salvage debug info, strip ramp-only intrinsics, optionally create `.noalloc`.

## `sources/llvm-project/llvm/lib/Transforms/Coroutines/Coroutines.cpp`
- Purpose: common coroutine infrastructure file providing shared utilities, `Shape` analysis, ABI initialization, intrinsic declaration checks, and well-formedness validation for coroutine intrinsics.
- Important symbols: `LowererBase::makeSubFnCall`, `declaresAnyIntrinsic`, `declaresIntrinsics`, `elideCoroFree`, `suppressCoroAllocs`, `Shape::analyze`, `Shape::invalidateCoroutine`, `Shape::cleanCoroutine`, `Shape::emitAlloc`, `Shape::emitDealloc`, `SwitchABI::init`, `AnyRetconABI::init`, intrinsic `checkWellFormed` methods.
- Behavior: `Shape::analyze` scans a function for coroutine intrinsics, records suspends/ends/frame ops, determines ABI from the `coro.id` flavor, and initializes ABI-specific lowering metadata. Validation functions enforce frontend/IR invariants for retcon and async intrinsics.
- Dependencies: coroutine ABI/shape/instruction classes, LLVM intrinsic lookup, call graph, local CFG utilities.
- Integration role: foundational library code consumed by all coroutine passes. Most other coroutine sources assume `Shape` has already classified the coroutine correctly and that intrinsic forms are valid.
- Risks: `declaresIntrinsics` only works for non-overloaded intrinsics; callers must understand that limitation. `Shape::analyze` and ABI `init` routines report fatal errors on malformed IR, so frontend bugs become hard pass failures here.
- Study notes: this file is the best place to understand the coroutine model LLVM expects before reading the heavier frame/split logic.
