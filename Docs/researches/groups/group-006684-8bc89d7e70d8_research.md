## `sources/llvm-project/llvm/lib/Transforms/Scalar/ScalarizeMaskedMemIntrin.cpp`
Purpose: function pass that lowers unsupported masked memory intrinsics into scalar IR/control-flow, one lane at a time. It covers `masked_load`, `masked_store`, `masked_gather`, `masked_scatter`, `masked_expandload`, `masked_compressstore`, and experimental vector histogram intrinsics.

Important symbols/configuration:
- `ScalarizeMaskedMemIntrinLegacyPass`, `ScalarizeMaskedMemIntrinPass`, `runImpl`: pass entrypoints for legacy and new PM.
- `optimizeBlock` / `optimizeCallInst`: scan calls and dispatch on intrinsic ID.
- `isConstantIntVector`: fast-path detector for fully constant masks.
- `adjustForEndian`: maps scalar bit tests to lane order on big-endian targets.
- Per-intrinsic helpers `scalarizeMaskedLoad/Store/Gather/Scatter/ExpandLoad/CompressStore/VectorHistogram`.
- Target legality gates via `TargetTransformInfo`: `isLegalMasked*`, `forceScalarizeMasked*`, `isLegalMaskedVectorHistogram`, plus `hasBranchDivergence`.

Dependencies:
- Heavy use of IR construction utilities: `IRBuilder`, `SplitBlockAndInsertIfThen`, `DomTreeUpdater`.
- Depends on `DataLayout` for endianness, lane alignment adjustment, and pointer arithmetic.
- Uses `VectorUtils::isSplatValue` for predicated load/store fast paths.
- Uses profile helpers `getExplicitlyUnknownBranchWeightsIfProfiled` for gather/scatter branches.

Integration role:
- This is a legalization/canonicalization pass between vector IR generation and target lowering. It preserves `TargetIRAnalysis`; tries to preserve `DominatorTreeAnalysis` with lazy DT updates.
- It scalarizes only fixed-width vectors; scalable vectors are explicitly rejected in `optimizeCallInst`.

Risks:
- Scalarization introduces many basic blocks and PHIs, so it can expand CFG size sharply.
- Semantics depend on careful flag selection around divergence: non-divergent targets may bitcast masks to scalar integers for better codegen, divergent targets fall back to per-lane `extractelement`.
- Alignment is reduced to `commonAlignment(vectorAlign, elementSize)` for scalar memory ops; mistakes here would silently miscompile.
- Histogram scalarization currently assumes void return and only the listed experimental intrinsic IDs.

Study notes:
- The file has three recurring lowering patterns: all-true shortcut, constant-mask straight-line scalarization, and variable-mask CFG expansion.
- `masked_expandload` / `masked_compressstore` are notable because the pointer advances only on active lanes, requiring pointer PHIs in the CFG.
- Gather/scatter preserve profile metadata conservatively by marking branch weights explicitly unknown rather than inventing VP-derived probabilities.

## `sources/llvm-project/llvm/lib/Transforms/Scalar/Scalarizer.cpp`
Purpose: general vector scalarization pass that rewrites vector operations into scalars or smaller fixed vectors to expose scalar optimization opportunities or retarget wide vectors to smaller legal widths.

Important symbols/configuration:
- `VectorSplit`: core split description (`NumPacked`, `NumFragments`, `SplitTy`, optional `RemainderTy`).
- `Scatterer`: lazy lane/fragment extractor with caching for vector values and vector-pointer bases.
- `ScalarizerVisitor`: `InstVisitor` implementation with handlers for arithmetic, compares, casts, GEPs, insertelement/extractelement, shuffles, PHIs, loads/stores, intrinsics, freeze.
- `getVectorSplit`: decides whether to fully scalarize or fragment into smaller vectors based on `ScalarizeMinBits`, pointer element types, and vector width.
- `getVectorLayout`: load/store splitting helper carrying per-fragment alignment.
- `splitCall`: handles only trivially scalarizable LLVM intrinsics, including struct-of-fixed-vector returns.
- `finish`: reconstructs full vectors/structs if remaining users still need vector form, then deletes dead scalarized instructions.

Dependencies:
- Requires `DominatorTree` to avoid bad behavior on unreachable blocks and to place scattered forms safely.
- Uses `TargetTransformInfo` mainly for intrinsic scalarization queries such as overload positions and scalar/vector operand conventions.
- Uses `RecursivelyDeleteTriviallyDeadInstructionsPermissive` for cleanup after deferred replacement.
- IRBuilder plus `VectorUtils`/intrinsic helpers drive most rebuilding.

Integration role:
- This is a broad scalar canonicalization pass over fixed vectors, not just masked memory. It can either fully scalarize or split into sub-vectors depending on `ScalarizeMinBits`.
- Options influence behavior materially: `ScalarizeVariableInsertExtract`, `ScalarizeLoadStore`, `ScalarizeMinBits`.
- Preserves dominator tree in both legacy and new PM paths.

Risks:
- The split logic is intentionally conservative when operand/result fragment shapes differ; non-default `ScalarizeMinBits` can cause many bailouts.
- Variable `insertelement` / `extractelement` are only scalarized when fully scalarized (`NumPacked == 1`), otherwise semantics/cost get too messy.
- `visitBitCastInst` has several size-ratio cases; odd bitwidth relationships or remainder fragments are rejected.
- Metadata transfer is selective; only a whitelist is copied, so debugging alias/optimization behavior depends on that filter.
- Load/store scalarization only handles simple memory ops.

Study notes:
- The pass architecture is “scatter now, gather later”: create fragment IR eagerly, defer final vector reconstruction until `finish`.
- `Scatterer` contains an optimization for walking back `InsertElementInst` chains and caching previously seen scalar lanes.
- Struct-return intrinsic handling is specialized: `isStructOfMatchingFixedVectors` plus `visitExtractValueInst` and `finish` support intrinsics like multi-vector returns without scalarizing arbitrary structs.

## `sources/llvm-project/llvm/lib/Transforms/Scalar/SeparateConstOffsetFromGEP.cpp`
Purpose: rewrites GEPs to separate constant byte offsets from variable addressing expressions, improving common-subexpression reuse and allowing backends to fold `base + immediate` more effectively. Optional `LowerGEP` mode further lowers multi-index GEPs into chains of single-index pointer adds.

Important symbols/configuration:
- CLI flags:
  - `disable-separate-const-offset-from-gep`: hard-disable the pass.
  - `reassociate-geps-verify-no-dead-code`: unit-test-only dead-code check.
- `ConstantOffsetExtractor`: recursive expression walker/rebuilder that finds a reassociable constant within a GEP index expression and produces a new “index without constant offset”.
- Key extractor methods: `Find`, `Extract`, `find`, `canTraceInto`, `distributeCastsAndCloneChain`, `removeConstOffset`, `applyCasts`.
- `SeparateConstOffsetFromGEP`: main implementation with `splitGEP`, `reorderGEP`, `lowerToSingleIndexGEPs`, `accumulateByteOffset`, `canonicalizeArrayIndicesToIndexSize`, `reuniteExts`.
- Dominator-based CSE helpers: `DominatingAdds`, `DominatingSubs`, `findClosestMatchingDominator`.

Dependencies:
- Requires `DominatorTree`, `LoopInfo`, `TargetLibraryInfo`, and lazily accessed `TargetTransformInfo`.
- Uses `DataLayout` extensively for pointer index widths, sequential strides, struct field offsets, object sizes.
- Uses `PatternMatch` for post-pass `reuniteExts` peepholes.
- `MemoryBuiltins`/`ValueTracking` support legality reasoning such as underlying object size and non-negativity.

Integration role:
- This is an address-calculation normalization pass intended to unblock later CSE/LICM/CodeGenPrepare and improve backend addressing mode formation.
- `splitGEP` handles both ordinary GEP indices and ptradd-like constant offsets already present in the base operand.
- New PM preserves CFG analyses only; the transform rewrites instructions but does not change control flow.

Risks:
- Correctness relies on nuanced no-wrap/inbounds reasoning. The code carefully recomputes `GEPNoWrapFlags` after extraction; preserving too much would miscompile.
- `ConstantOffsetExtractor` only traces through `add`, `sub`, and disjoint `or`, with detailed sext/zext/trunc rules; unsupported algebraic shapes simply bail out.
- Scalable indexed types are skipped because “constant” offsets are not truly constant there.
- `reorderGEP` and `canReorderAddSextToGEP` rely on object-size and non-negativity proofs; these are intentionally conservative.
- `lowerToSingleIndexGEPs` may create “uglygep” chains; profitability is partly delegated to later passes and TTI legality checks.

Study notes:
- There are two distinct optimizations here: extracting byte offsets, and reuniting previously distributed `sext`s (`sext(a)+sext(b)` back to `sext(a+b)` when dominated by an `nsw` add/sub).
- `Extract` also reports `PreservesNUW`, allowing the caller to decide whether reassociation invalidates unsigned-wrap guarantees.
- The pass processes reachable blocks in reverse postorder, then performs a dominator-tree walk for `reuniteExts`, so its cleanup/canonicalization story is split into two phases.
