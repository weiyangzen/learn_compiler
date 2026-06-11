## `sources/llvm-project/llvm/lib/Transforms/IPO/AttributorAttributes.cpp`

This chunk implements a large set of LLVM Attributor abstract attributes and shared helpers used to infer, propagate, and manifest IR attributes interprocedurally. It is part of IPO Attributor deduction and operates over `IRPosition`s such as functions, arguments, call sites, returned values, and floating values.

Important configuration and instrumentation:
- Hidden command-line options:
  - `-attributor-manifest-internal` enables internal string attributes such as `"no-capture-maybe-returned"`.
  - `-max-heap-to-stack-size` controls heap-to-stack conversion size threshold.
  - `-attributor-max-potential-values` and `-attributor-max-potential-values-iterations` tune potential value tracking.
- Statistics include abstract attribute creation, indirect call promotion, and many per-attribute manifestation counters via `STATS_DECLTRACK_*`.

Core helper patterns:
- Generic propagation templates:
  - `AAReturnedFromReturnedValues` clamps return-position state from all returned values.
  - `AAArgumentFromCallSiteArguments` clamps argument state from all call-site arguments.
  - `AACalleeToCallSite` propagates callee function/return state to call-site positions.
- `followUsesInMBEC` reasons about uses in must-be-executed contexts, including limited conditional-branch path merging.
- Offset helpers such as `stripAndAccumulateOffsets`, `getMinimalBaseOfPointer`, and `constructPointer` support pointer/range reasoning.
- `ReachabilityQueryInfo` and `CachedReachabilityAA` provide cached intra/inter reachability query infrastructure.

Major visible attributes and roles:
- `AAPointerInfo` tracks memory accesses to a pointer by offset ranges. It records reads, writes, assumptions, remote/local instructions, returned offsets, and supports interference queries with threading, dominance, execution-domain, kernel-lifetime, and reachability reasoning.
- `AANoUnwind`, `AANoSync`, `AANoFree`, `AANoRecurse`, `AANonConvergent`, `AAWillReturn`, `AANoReturn`, and `AAMustProgress` infer function/call-site control and side-effect properties from contained instructions and callees.
- `AANonNull`, `AADereferenceable`, and `AAAlign` infer pointer facts from IR attributes, known value tracking, memory uses, assumptions, and must-be-executed contexts.
- `AANoAlias` reasons about alloca/null/byval/noalias facts, call-site noalias preservation, capture behavior, alias analysis, and memory behavior.
- `AAIsDead` computes dead functions, blocks, edges, instructions, arguments, call-site args, returns, stores, and fences. Manifestation deletes dead IR or rewrites uses to `undef`.
- `AAUndefinedBehavior` identifies instructions known or assumed to cause UB, especially null memory accesses, undef branch conditions, and `nonnull`/`noundef` violations.
- `AAInstanceInfo` tracks values assumed dynamically unique for analysis.
- `AANoCapture` tracks capture in memory, integer state, and returns, integrating IR `captures` attributes and use traversal.
- `AAValueSimplify` provides simplification candidates and manifests replacements, including reproducing instructions at valid insertion points when needed.
- `AAHeapToStackFunction` begins heap-to-stack conversion logic for removable allocations and frees; this chunk ends mid-`manifest`.

Dependencies are broad LLVM IR, analysis, and transform utilities: Attributor APIs, AliasAnalysis, AssumptionCache, CaptureTracking, CycleAnalysis, LazyValueInfo, ScalarEvolution, TargetTransformInfo, ValueTracking, IR instruction/type classes, intrinsics for AMDGPU/NVPTX, BasicBlockUtils, Local, ValueMapper, and allocator-backed Attributor state.

Integration role:
- This file is the concrete implementation layer for many abstract attributes declared in `Attributor.h`.
- It uses Attributor query APIs such as `getAAFor`, `lookupAAFor`, `checkForAllUses`, `checkForAllReturnedValues`, `checkForAllCallSites`, `checkForAllInstructions`, and `hasAssumedIRAttr`.
- Manifest methods directly schedule IR changes through Attributor mechanisms like `deleteAfterManifest`, `changeUseAfterManifest`, `manifestAttrs`, `removeAttrs`, `registerFunctionSignatureRewrite`, and `changeToUnreachableAfterManifest`.

Risks and sharp edges:
- Many deductions depend on assumed information and must correctly record dependencies; missing dependencies could make fixed-point results unsound.
- Pointer offset/range tracking uses conservative unknown states, but PHI/loop handling is explicitly limited.
- Threading and GPU execution-domain reasoning is complex; several paths conservatively bail out when synchronization cannot be ignored.
- Reachability caching depends on stable exclusion-set uniquing and liveness invalidation.
- Manifestation mutates IR aggressively, so correctness depends on preserving valid dominance, insertion points, musttail constraints, and ABI-relevant attributes.
- Several comments mark incomplete precision or TODOs around recursive branches, call-site-specific value/liveness, noalias synchronization, debug-info salvage, and target-specific alignment handling.

Study notes:
- Start with the three generic propagation templates; many later attributes are thin specializations of those patterns.
- `AAPointerInfo` is central for memory reasoning and worth reading with its `Access`, `RangeTy`, and `OffsetInfo` definitions from headers.
- `AAIsDeadFunction::updateImpl` is a compact example of Attributor fixed-point liveness propagation through CFG successors.
- `AANoCaptureImpl::updateImpl` shows the bit-state style used by many attributes: build a temporary state from facts, intersect assumptions, then clamp or pessimize.
- This is only the first chunk; heap-to-stack manifestation and later attributes are incomplete here.
