## `sources/llvm-project/llvm/lib/Transforms/Instrumentation/ControlHeightReduction.cpp`

Purpose: implements LLVM’s CHR pass, which reduces control-flow height on hot/profile-biased paths by merging multiple biased branches/selects into one speculative guard, cloning the affected region into hot/original and cold/unoptimized paths, and constant-folding the hot path.

Important symbols/configuration:
- `DisableCHR`, `ForceCHR`, `CHRBiasThreshold`, `CHRMergeThreshold`, `CHRDupThreshsold`, `CHRModuleList`, `CHRFunctionList`: hidden CLI knobs controlling enablement, bias cutoff, minimum merge count, clone cap, and file-based filtering.
- `parseCHRFilterFiles()`: populates `CHRModules`/`CHRFunctions`; exits the process on file read failure.
- `CHRStats`: tracks total candidate branches/selects and static/profile-weighted reductions.
- `RegInfo`: per-region summary with `HasBranch` and biased `SelectInst`s.
- `CHRScope`: core tree structure for adjacent/nested regions, storing `RegInfos`, `Subs`, `BranchInsertPoint`, bias sets, `CHRRegions`, and per-region `HoistStopMap`.
- `CHR`: pass engine. Pipeline in `run()` is `findScopes -> splitScopes -> classifyBiasedScopes -> filterScopes -> setCHRRegions -> sortScopes -> transformScopes`.
- `ControlHeightReductionPass::run(...)`: new-PM function pass entry; requires `ProfileSummaryAnalysis`, `BlockFrequencyAnalysis`, `DominatorTreeAnalysis`, `RegionInfoAnalysis`, and `OptimizationRemarkEmitterAnalysis`.

Dependencies and mechanics:
- Region-based analysis is central: `RegionInfo` drives scope discovery and adjacency logic (`appendable`, `split`, recursive `findScopes`).
- Profile metadata drives bias classification via `extractBranchProbabilities`, `checkBiasedBranch`, `checkBiasedSelect`, and `ProfileSummaryInfo::isFunctionEntryHot`.
- Dominance/speculation checks gate legality: `isHoistable`, `checkHoistValue`, `getBaseValues`, `hoistValue`.
- Transformation uses `SplitBlock`, `CloneBasicBlock`, `RemapInstruction`, PHI repair, branch weight metadata, and `freeze`/logical-and composition in `addToMergedCondition`.

Integration role:
- This is an instrumentation/PGO-guided IR transform, not a frontend feature. It rewrites hot conditional regions after profile data is available and reports optimization remarks for both wins and misses.
- It preserves nothing on change (`PreservedAnalyses::none()`), reflecting CFG and IR mutation.

Risks / sharp edges visible here:
- Legality is conservative: skips loops, address-taken blocks, coroutine `coro_id`, convergent calls, and `cannotDuplicate()` calls. Missing these guards would miscompile cloned CFG.
- The transform depends heavily on dominance and region invariants; many `assert`s encode required structure rather than recovering gracefully.
- `CHRDupThreshsold` limits repeated cloning, but deep/nested scopes can still increase code size.
- `parseCHRFilterFiles()` uses `std::exit(1)` on configuration errors, which is operationally blunt for a compiler pass.
- Hoisting is speculative and only allows a narrow instruction set plus `isSafeToSpeculativelyExecute`; unsupported but semantically safe expressions may block optimization.
- `insertTrivialPHIs()` rewrites outside users and removes lifetime markers around dynamic allocas; this is correctness-sensitive and worth tracing carefully.

Study notes:
- Best entrypoints for reading are `CHR::run()`, then `findScope()`, `splitScope()`, and `transformScopes(CHRScope*, ...)`.
- The pass’s key idea is: find chains of biased conditionals that share hoistable/common condition inputs, hoist those inputs to one pre-entry block, clone the region, guard with one merged condition, and fold individual hot-path branches/selects to constants.
- `addToMergedCondition()` is the semantic center: it normalizes false-biased conditions, freezes poison-prone values, and builds the merged predicate with logical `and`.

## `sources/llvm-project/llvm/lib/Transforms/Instrumentation/DataFlowSanitizer.cpp`

Purpose: implements LLVM’s DataFlowSanitizer module pass. It instruments IR to propagate per-byte taint labels and optional origins through values, memory, calls, returns, and selected control-flow/data events, using TLS and shadow/origin memory mappings.

Important symbols/configuration:
- Shadow/origin model constants: `ShadowWidthBits = 8`, `OriginWidthBits = 32`, `ArgTLSSize = 800`, `RetvalTLSSize = 800`, `ShadowTLSAlignment`, `MinOriginAlignment`.
- CLI flags control behavior in detail: ABI lists (`ClABIListFiles`), pointer/offset taint combination (`ClCombinePointerLabelsOnLoad/Store`, `ClCombineOffsetLabelsOnGEP`, `ClCombineTaintLookupTables`), debug/event callbacks, select-control-flow tainting, origin tracking (`ClTrackOrigins`), wrapper/personality handling, and global renaming.
- `MemoryMapParams` plus per-arch constants (`Linux_AArch64_MemoryMapParams`, `Linux_X86_64_MemoryMapParams`, `Linux_LoongArch64_MemoryMapParams`, `Linux_S390X_MemoryMapParams`) define application→shadow/origin address translation.
- `DFSanABIList`: wraps `SpecialCaseList` queries for function/module/global categories such as `uninstrumented`, `functional`, `discard`, `custom`, `force_zero_labels`, `skip`.
- `TransformedFunction` and `transformFunctionAttributes(...)`: describe/customize rewritten wrapper signatures while preserving call-site attributes.
- `DataFlowSanitizer`: module-level owner for runtime declarations, ABI decisions, mapping logic, and orchestration.
- `DFSanFunction`: per-function instrumentation state, including shadow/origin caches, TLS helpers, local alloca shadow/origin mapping, PHI fixups, and origin-store thresholding.
- `DFSanVisitor`: `InstVisitor` that instruments individual instructions.

Dependencies and mechanics:
- Module initialization (`initializeModule`) is Linux-only and arch-restricted to aarch64/x86_64/loongarch64/systemz; unsupported targets call `report_fatal_error`.
- Runtime integration is explicit: declares many `__dfsan_*` helpers/callbacks and tracks them in `DFSanRuntimeFunctions` to avoid reinstrumentation.
- ABI rewriting is central. Instrumented functions get a `.dfsan` suffix; uninstrumented ones may get `dfsw$`/`dfso$` wrappers or custom `__dfsw_/__dfso_` shims depending on `WrapperKind`.
- Argument/return shadow/origin transport uses TLS globals `__dfsan_arg_tls`, `__dfsan_retval_tls`, `__dfsan_arg_origin_tls`, `__dfsan_retval_origin_tls`.
- Memory taint propagation uses shadow/origin address computation (`getShadowOffset`, `getShadowAddress`, `getShadowOriginAddress`), optimized fast paths for common load sizes, and callbacks for harder origin cases.
- Per-instruction logic is explicit for loads/stores, atomics/libatomic calls, selects, GEP, aggregates, memintrinsics, calls/returns, PHIs, and conditionals.

Integration role:
- This is a whole-module instrumentation pass (`DataFlowSanitizerPass::run(Module&, ...)`) that rewrites function ABIs, injects runtime dependencies, and invalidates `GlobalsAA`.
- It sits late enough to see lowered IR/control flow, but before codegen so runtime-visible ABI changes and added helpers remain legal.

Risks / sharp edges visible here:
- Strong platform assumptions: Linux-only, specific virtual address layouts, fixed TLS sizes, and comments saying some constants must stay in sync with runtime `dfsan.cpp`.
- ABI mismatch handling is complex; wrappers, aliases, extern-weak checks, varargs, musttail calls, and invoke/custom wrapper interactions are all delicate.
- Overflow behavior is intentionally lossy: oversized arg/retval TLS payloads silently degrade to zero shadow/origin.
- Some atomic support is conservative or lossy. RMW/CAS zero out shadows to avoid races; libatomic exchange/compare-exchange comments explicitly admit possible false positives/negatives because shadow/origin operations are not atomic.
- Origin tracking has multiple modes and heuristics (`useCallbackLoadLabelAndOrigin`, thresholded `__dfsan_maybe_store_origin` fallback), so accuracy/perf tradeoffs are embedded in the IR rewrite.
- `ClDebugNonzeroLabels` performs a second CFG-splitting phase after main instrumentation, which complicates dominance/caching behavior.
- `getShadowTy` collapses most non-aggregate types to the primitive shadow type; understanding aggregate expansion/collapse is necessary to follow correctness.

Study notes:
- Read in this order: `runImpl()`, `initializeModule()/initializeRuntimeFunctions()`, `DFSanFunction` shadow/origin helpers, then `DFSanVisitor` instruction handlers.
- The conceptual model is: every value has a shadow label, optionally an origin; memory has parallel shadow/origin regions; function boundaries use TLS unless native ABI wrappers intervene.
- The main reusable patterns are `collapseToPrimitiveShadow`/`expandFromPrimitiveShadow`, `combineShadows`, `combineOrigins`, and the load/store helpers; most visitor methods are thin specializations of those primitives.
- For call handling, distinguish three cases: direct instrumented ABI calls, wrapped uninstrumented/native ABI calls, and custom wrappers with appended shadow/origin arguments.
