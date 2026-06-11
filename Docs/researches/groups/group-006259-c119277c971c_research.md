## `sources/llvm-project/llvm/lib/Analysis/ObjCARCAnalysisUtils.cpp`
- Purpose: shared ARC-analysis utility code plus a global switch to enable/disable Objective-C ARC optimizations.
- Important symbols/config: `EnableARCOpts` is bound to hidden CLI flag `-enable-objc-arc-opts` via `cl::opt<bool, true>`. `IsPotentialRetainableObjPtr(const Value *, AAResults &)` refines the simpler retainable-pointer predicate with alias analysis.
- Dependencies: `ObjCARCAnalysisUtils.h`, `AliasAnalysis.h`, `CommandLine.h`; relies on `AAResults::pointsToConstantMemory`.
- Integration role: feeds ARC optimization passes with a conservative “is this an ObjC retainable pointer worth tracking?” decision, excluding constant-memory objects and loads from constant-memory pointers.
- Risks/study notes: correctness depends on AA precision; false negatives here suppress ARC transforms. The load special-case matters because the loaded pointer itself may look retainable while its storage is provably constant.

## `sources/llvm-project/llvm/lib/Analysis/ObjCARCInstKind.cpp`
- Purpose: classifies IR values/calls into ARC-specific instruction categories and exposes property predicates over those categories.
- Important symbols/config: `operator<<` for `ARCInstKind`; `GetFunctionClass`, `GetARCInstKind`; property queries including `IsUser`, `IsRetain`, `IsAutorelease`, `IsForwarding`, `IsNoopOnNull`, `IsNoopOnGlobal`, `IsAlwaysTail`, `IsNeverTail`, `IsNoThrow`, `CanInterruptRV`, `CanDecrementRefCount`.
- Dependencies: `ObjCARCInstKind.h`, `ObjCARCAnalysisUtils.h`, `IR/Intrinsics.h`; hardwires knowledge of Objective-C intrinsics and delegates unknown calls to `GetCallSiteClass`.
- Integration role: central semantic classifier for ARC opts. It maps LLVM ObjC intrinsics to optimizer meaning, ignores ARC annotation intrinsics, and treats many ordinary IR opcodes as inert/pass-through for ARC.
- Risks/study notes: this file is intentionally semantic and name/intrinsic-sensitive; new intrinsics or changed runtime semantics must be reflected here. The inert/use-only intrinsic whitelists are conservative and incomplete by comment, so behavior may skew toward missed optimization rather than unsoundness.

## `sources/llvm-project/llvm/lib/Analysis/OptimizationRemarkEmitter.cpp`
- Purpose: analysis/pass wrapper for emitting optimization remarks, optionally annotated with block hotness.
- Important symbols/config: `OptimizationRemarkEmitter` constructors, `invalidate`, `computeHotness`, `emit`; legacy wrapper `OptimizationRemarkEmitterWrapperPass`; new-PM `OptimizationRemarkEmitterAnalysis`.
- Dependencies: `BranchProbabilityInfo`, `LazyBlockFrequencyInfo`, `LoopInfo`, `ProfileSummaryInfo`, `DominatorTree`, `LLVMContext`, pass-registration macros.
- Integration role: gives optimization passes a uniform way to emit diagnostics while depending on BFI only when the context requests hotness. Legacy PM pulls `LazyBlockFrequencyInfoPass` and `ProfileSummaryInfoWrapperPass`; new PM uses `BlockFrequencyAnalysis` and `ModuleAnalysisManagerFunctionProxy`.
- Risks/study notes: the single-arg constructor recomputes DT/LI/BPI/BFI locally, which is useful for ad hoc use but duplicates analysis cost. `invalidate` resets owned BFI first; afterward the `BFI` invalidation check is effectively unreachable when only `OwnedBFI` supplied the pointer.

## `sources/llvm-project/llvm/lib/Analysis/OverflowInstAnalysis.cpp`
- Purpose: pattern-match overflow-check idioms around multiply-with-overflow intrinsics.
- Important symbols/config: `isCheckForZeroAndMulWithOverflow(Value *Op0, Value *Op1, bool IsAnd, Use *&Y)` and its simpler overload.
- Dependencies: `OverflowInstAnalysis.h`, `Instructions.h`, `PatternMatch.h`; matches `icmp` against zero, `extractvalue` index `1`, and `llvm.[us]mul.with.overflow`.
- Integration role: recognizes canonical forms like `X != 0 && overflow(smul/umul(X, Y))` or the De Morgan equivalent for OR with a negated overflow bit, then returns the `Use` for the other multiplicand.
- Risks/study notes: very shape-sensitive. It only accepts overflow-bit extraction at index 1 and direct intrinsic structure, so algebraically equivalent but differently formed IR will miss. Useful when studying canonicalization expectations for overflow folding.

## `sources/llvm-project/llvm/lib/Analysis/PHITransAddr.cpp`
- Purpose: implements `PHITransAddr`, which rewrites address-like expressions across CFG edges through PHI translation, optionally inserting equivalent instructions.
- Important symbols/config: hidden flag `-gvn-add-phi-translation`; helper `canPHITrans`; validation via `verifySubExpr`/`verify`; translation core `translateSubExpr`, `translateValue`, `translateWithInsertion`, `insertTranslatedSubExpr`.
- Dependencies: instruction simplification/value tracking, dominator tree, constants/instructions, command-line support, debug/error streams.
- Integration role: supports analyses/transforms such as GVN by expressing an address in predecessor context. It handles PHIs, casts, GEPs, and optionally `add` with constant RHS; it also consults `DT`, `DL`, `TLI`, and `AC` for simplification and dominance checks.
- Risks/study notes: supported expression grammar is deliberately narrow; unsupported instructions fail translation. State management around `InstInputs` is subtle and correctness-critical. Insertion mode can synthesize instruction chains in predecessors, and the file explicitly questions the cost tradeoff for add translation.

## `sources/llvm-project/llvm/lib/Analysis/PhiValues.cpp`
- Purpose: computes non-PHI values reachable from each PHI through PHI-only edges, with cache invalidation on IR mutation.
- Important symbols/config: `PhiValuesCallbackVH` invalidation hooks, `processPhi`, `getValuesForPhi`, `invalidateValue`, `releaseMemory`, `print`; analysis and printer/wrapper passes.
- Dependencies: `PhiValues.h`, `SmallVector`, `Instructions.h`, pass initialization.
- Integration role: uses Tarjan SCC discovery with Nuutila-style improvements over the PHI graph. Caches SCC-wide reachable sets (`ReachableMap`) and filtered non-PHI sets (`NonPhiReachableMap`) keyed by depth/component number.
- Risks/study notes: invalidation scans all cached reachable sets to find components touching a value, which is simple but potentially expensive. The callback value handles guard against stale caches after deletion or RAUW, but only for tracked values already seen during traversal.

## `sources/llvm-project/llvm/lib/Analysis/PostDominators.cpp`
- Purpose: constructs and exposes post-dominator trees in both legacy and new pass managers.
- Important symbols/config: `PostDominatorTreeWrapperPass`, `PostDominatorTreeAnalysis`, `createPostDomTree`, printer pass, `ExpensiveChecksEnabled`.
- Dependencies: `PostDominators.h`, IR/pass-manager headers, pass initialization, `VerifyDomInfo` global behavior.
- Integration role: recalculates `PostDominatorTree` per function and offers verification/printing. The custom `dominates(const Instruction *, const Instruction *)` handles cross-block queries via basic-block post-dominance and same-block ordering with PHI special-casing.
- Risks/study notes: same-block semantics are intentionally different from ordinary instruction order; two PHIs are treated as unordered. Invalidation preserves results when function CFG analyses are preserved, reflecting CFG-centric dependency.

## `sources/llvm-project/llvm/lib/Analysis/ProfileSummaryInfo.cpp`
- Purpose: provides module-level access to profile summary metadata and hot/cold threshold logic for PGO and sample PGO.
- Important symbols/config: CLI flags `-partial-profile`, `-scale-partial-sample-profile-working-set-size`, `-partial-sample-profile-working-set-size-scale-factor`; methods `refresh`, `computeThresholds`, `computeThreshold`, `getProfileCount`, `isHotCount`, `isColdCount`, `isHotCallSite`, `isColdCallSite`, `hasPartialSampleProfile`.
- Dependencies: `ProfileSummaryInfo.h`, `BlockFrequencyInfo`, `ProfileSummary`, `ProfileCommon`, command-line support, `std::optional`.
- Integration role: bridges raw profile summary metadata on `Module` to easy predicates consumed by inlining and remark infrastructure. It also exposes working-set-size heuristics and legacy/new-PM wrapper/printer passes.
- Risks/study notes: threshold computation adjusts equal hot/cold thresholds to avoid overlapping classification. Sample PGO paths prefer instruction metadata over BFI; missing callsite metadata can make sampled callers’ calls appear cold by heuristic. Partial-sample working-set scaling materially changes “large/huge” classification.

## `sources/llvm-project/llvm/lib/Analysis/PtrUseVisitor.cpp`
- Purpose: implements small core helpers for pointer-use traversal infrastructure.
- Important symbols/config: `detail::PtrUseVisitorBase::enqueueUsers` and `adjustOffsetForGEP`.
- Dependencies: `PtrUseVisitor.h`, `Instruction.h`, `Instructions.h`.
- Integration role: maintains a worklist of `Use` objects with offset-tracking metadata. `enqueueUsers` deduplicates uses via `VisitedUses`; `adjustOffsetForGEP` folds constant GEP offsets into the running signed offset when possible using `DataLayout`.
- Risks/study notes: offset tracking is intentionally best-effort. Once `IsOffsetKnown` is false or `accumulateConstantOffset` fails, downstream consumers must treat offsets conservatively. This file is a thin implementation layer; most behavior lives in the header/template visitor logic.

## `sources/llvm-project/llvm/lib/Analysis/RegionInfo.cpp`
- Purpose: implements SESE region detection analysis and pass plumbing.
- Important symbols/config: explicit template instantiations for `RegionBase`/`RegionNodeBase`/`RegionInfoBase`; stats `numRegions`, `numSimpleRegions`; CLI flags `-verify-region-info` and `-print-region-style`; `RegionInfo::recalculate`, legacy `RegionInfoPass`, new-PM `RegionInfoAnalysis`.
- Dependencies: dominance frontier, dominator/postdominator analyses, `RegionInfoImpl.h`, pass registration, optional debug-only region viewer support.
- Integration role: builds a top-level region from function entry and delegates detailed discovery to `calculate(F)` in the base/impl layer. Requires DT, PDT, and DF in both PMs.
- Risks/study notes: correctness is CFG-analysis-dependent; invalidation is tied to CFG preservation. Statistics and verification can be expensive. The actual region formation logic is mostly elsewhere, so this file is orchestration-heavy rather than algorithm-heavy.

## `sources/llvm-project/llvm/lib/Analysis/RegionPass.cpp`
- Purpose: implements the legacy region pass manager (`RGPassManager`) and `RegionPass` base behavior.
- Important symbols/config: queue builder `addRegionIntoQueue`, `RGPassManager::runOnFunction`, `dumpPassStructure`, `RegionPass::preparePassManager`, `assignPassManager`, `createPrinterPass`, `skipRegion`; local `PrintRegionPass`.
- Dependencies: `RegionPass.h`, `RegionInfo.h`, opt-bisect, pass timing/printing/debug/timer support.
- Integration role: runs region passes over all regions gathered from `RegionInfo`, performs initialization/finalization, preserves/removes analyses, verifies each current region after each pass, and integrates with legacy PM stack discipline.
- Risks/study notes: this is legacy-pass-manager infrastructure with manual analysis bookkeeping and region queue mutation concerns. It assumes region health can be checked locally after each pass; deeper `RegionInfo` verification is intentionally avoided for cost reasons.

## `sources/llvm-project/llvm/lib/Analysis/RegionPrinter.cpp`
- Purpose: Graphviz/dot printing and viewing support for region trees.
- Important symbols/config: hidden CLI flag `-only-simple-regions`; `DOTGraphTraits<RegionNode *>` and specialized `DOTGraphTraits<RegionInfo *>`; helper `printRegionCluster`; passes `RegionPrinter`, `RegionOnlyPrinter`, `RegionViewer`, `RegionOnlyViewer`; debug-only `viewRegion` helpers.
- Dependencies: `RegionPrinter.h`, `DOTGraphTraitsPass.h`, `RegionInfo.h`, `RegionIterator.h`, pass initialization, legacy function pass manager for debug viewers.
- Integration role: renders nested regions as dot subgraphs with color-coded clusters, suppresses backedge layout constraints, and exposes printer/viewer passes for tooling and debugging.
- Risks/study notes: subregion node labels are `"Not implemented"` here; visualization quality depends on the surrounding DOTGraphTraits helpers. Debug-only viewer helpers run a mini legacy FPM and require a defined function body.

## `sources/llvm-project/llvm/lib/Analysis/ReplayInlineAdvisor.cpp`
- Purpose: inline advisor that replays prior inline decisions from optimization-remark logs to stabilize inlining across experiments.
- Important symbols/config: `ReplayInlineAdvisor` constructor, `getReplayInlineAdvisor`, `getAdviceImpl`; uses `ReplayInlinerSettings` fields `ReplayFile`, `ReplayScope`, `ReplayFormat`, `ReplayFallback`; tracks `InlineSitesFromRemarks`, `CallersToReplay`, `HasReplayRemarks`.
- Dependencies: `ReplayInlineAdvisor.h`, `OptimizationRemarkEmitter.h`, `MemoryBuffer`, `LineIterator`, error handling.
- Integration role: parses text remarks of the form `'<callee>' inlined into '<caller>' at callsite ...;`, converts callsite debug locations with `formatCallSiteLocation`, and returns `DefaultInlineAdvice` carrying either forced-inline or negative advice. Falls back to always/never/original-advisor policy when no replay match exists.
- Risks/study notes: parsing is brittle by design and tied to remark text format. Replay identity is based on callee name plus formatted callsite location, so debug-info drift or formatting differences can invalidate matches. Constructor hard-fails on unreadable or malformed remark files.

## `sources/llvm-project/llvm/lib/Analysis/RuntimeLibcallInfo.cpp`
- Purpose: exposes runtime library call information as a module analysis and legacy immutable pass.
- Important symbols/config: `RuntimeLibraryAnalysis` constructors and `run`; `RuntimeLibraryInfoWrapper`; `createRuntimeLibraryInfoWrapperPass`; `RTLIB::RuntimeLibcallsInfo::invalidate`.
- Dependencies: `RuntimeLibcallInfo.h`, pass initialization.
- Integration role: lazily materializes `RTLIB::RuntimeLibcallsInfo` either from explicit target/ABI parameters captured in the analysis object or from the `Module` when absent. Legacy wrapper is an immutable pass preserving all analyses.
- Risks/study notes: invalidation assumes effective statelessness unless explicitly not preserved. The wrapper has two storage members visible here (`RTLA` in default ctor, `RTLCI` in parameterized ctor), so understanding actual data flow requires the header; this source alone shows the analysis is mostly thin plumbing around `RuntimeLibcallsInfo`.
