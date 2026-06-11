## `sources/llvm-project/llvm/include/llvm/ADT/GenericCycleImpl.h`
- Purpose: out-of-line template implementation for `GenericCycle`/`GenericCycleInfo`; computes cycle forests over CFGs, including irreducible cycles, without forcing heavy template code into all includers.
- Important symbols: `GenericCycle::contains`, `getExitBlocks`, `getExitingBlocks`, `getCyclePreheader`, `getCyclePredecessor`, `verifyCycle`, `verifyCycleNest`; `GenericCycleInfoCompute` drives DFS numbering and cycle discovery; `GenericCycleInfo::compute`, `splitCriticalEdge`, `getSmallestCommonCycle`, `verify`, `print`.
- Dependencies: relies on `GraphTraits` numbering/epoch APIs, CFG traversal helpers (`successors`, `predecessors`, `depth_first`), `SetVector`-backed block storage from the header, and debug facilities. Comments explicitly scope intended specializations to LLVM IR and Machine IR implementations.
- Integration role: this is the algorithmic core behind cycle analyses used by higher-level passes; it builds nested cycle trees, updates block-to-cycle maps, and supports limited incremental maintenance for critical-edge splitting.
- Risks: cycle identity is DFS-dependent by design; block numbering must stay valid (`verifyBlockNumberEpoch`); `ExitBlocksCache` correctness depends on every mutator clearing caches; `addBlockToCycle` appends blocks to parents but preserves insertion order rather than true traversal order (`FixMe`).
- Study notes: read `run()` first for discovery, then `dfs()` for numbering invariants, then `moveTopLevelCycleToNewParent()`/`updateDepth()` for nesting repair; debug-only verification encodes most structural assumptions.

## `sources/llvm-project/llvm/include/llvm/ADT/GenericCycleInfo.h`
- Purpose: public template API for representing cycles in any SSA-like CFG, abstracted over LLVM IR or Machine IR via `ContextT`.
- Important symbols: `GenericCycle` stores `ParentCycle`, `TopLevelCycle`, `Entries`, `Children`, `Blocks`, `Depth`, and `ExitBlocksCache`; `GenericCycleInfo` stores `Context`, `BlockNumberEpoch`, `BlockMap`, and `TopLevelCycles`.
- Dependencies: includes `GenericSSAContext.h`, `GraphTraits.h`, `SetVector`, debug/raw_ostream support; cycle tree traversal is exposed via custom child/top-level iterators and `GraphTraits<GenericCycle*>`.
- Integration role: this is the stable interface consumed by analyses/transforms that need cycle queries such as containment, entries, exits, depth, smallest common cycle, or printing/verification.
- Risks: `getHeader()` assumes at least one entry; mutating helpers are friend-only and must clear caches; comments note depth values are monotonic but not necessarily contiguous; top-level cycles use `nullptr` as an implicit parent convention.
- Study notes: the design separates representation from computation cleanly; `contains(const BlockT*)` is block-set membership, while `contains(const GenericCycle*)` is ancestry-aware and implemented in the `.Impl` file.

## `sources/llvm-project/llvm/include/llvm/ADT/GenericSSAContext.h`
- Purpose: trait-driven abstraction layer that lets generic analyses operate over different SSA IRs while still having IR-specific printing, def/use enumeration, and dominance types.
- Important symbols: `GenericSSATraits<_FunctionT>` is the specialization point; `GenericSSAContext` exposes `ValueRefT`, `ConstValueRefT`, `InstructionT`, `UseT`, `BlockT`, `FunctionT`, `DominatorTreeT`, plus helpers like `appendBlockDefs`, `appendBlockTerms`, `getDefBlock`, `print`, and uniformity-related predicates.
- Dependencies: only lightweight support headers here; real behavior is delegated to `GenericSSATraits` specializations and out-of-line implementations elsewhere.
- Integration role: `GenericCycleInfo` and generic uniformity analysis both use this as their IR adapter, so it is the key bridge between CFG/value algorithms and concrete IR types.
- Risks: the class is stateful because MIR printing needs the owning function; incorrect or incomplete trait specializations will break analyses at compile time or via mismatched semantics.
- Study notes: this header is mostly interface contract; useful to read as a checklist of what an IR specialization must provide rather than as executable logic.

## `sources/llvm-project/llvm/include/llvm/ADT/GenericUniformityImpl.h`
- Purpose: out-of-line implementation of generic uniformity/divergence analysis, including control-induced divergence through sync dependence and cycle-exit temporal divergence.
- Important symbols: `ModifiedPostOrder` builds a cycle-aware traversal order; `GenericSyncDependenceAnalysis` caches per-branch `DivergenceDescriptor`s (`JoinDivBlocks`, `CycleDivBlocks`, `BlockLabels`); `DivergencePropagator` performs label propagation; `GenericUniformityAnalysisImpl` owns the main worklist, tracked uniform values, divergent terminators, assumed-divergent cycles, divergent-exit cycles, and temporal divergence records.
- Dependencies: tightly coupled to `GenericCycleInfo`, dominator trees, SSA context hooks, and optional `TargetTransformInfo`; uses CFG traversal, cycle exits, phi iteration, and debug printing extensively.
- Integration role: this is the analysis engine behind `GenericUniformityInfo`; it starts from target/IR-provided divergence seeds, propagates through data flow and control-flow joins, and records both definition-time and use-time divergence effects.
- Risks: comments explicitly say the analysis is not incrementally updatable and should not be preserved by transforms; several `FIXME`s remain around live-at-exit precision and phi/undef handling; irreducible control flow needs repeated propagation and conservative “assumed divergent” treatment.
- Study notes: follow the pipeline in this order: `ModifiedPostOrder::compute`, `DivergencePropagator::computeJoinPoints`, `analyzeControlDivergence`, then `compute()`’s worklist loop; the comments are unusually important because they explain the SSA-construction analogy and reducible/irreducible distinctions.

## `sources/llvm-project/llvm/include/llvm/ADT/GenericUniformityInfo.h`
- Purpose: public wrapper around the generic uniformity implementation, exposing a small query/print API while hiding implementation details behind a `unique_ptr`.
- Important symbols: `GenericUniformityInfo`, `GenericUniformityAnalysisImplDeleter`, `compute()`, `isDivergentAtDef`, `isDivergentAtUse`, `hasDivergentTerminator`, `getTemporalDivergenceList`, `print`.
- Dependencies: depends directly on `GenericCycleInfo` and a dominator tree, optionally `TargetTransformInfo`; the deleter exists to avoid a libc++/`is_invocable` issue called out in comments.
- Integration role: intended as the consumable analysis result object for passes; construction wires up the implementation, and default construction represents “analysis not computed”.
- Risks: `compute()` assumes `DA` exists, so the default constructor is for empty/query-only states until a real instance is built; several query methods intentionally treat missing analysis as “uniform”.
- Study notes: this file is thin by design; most behavior is in `GenericUniformityImpl.h`, so this header is best read as the API surface and ownership model.

## `sources/llvm-project/llvm/include/llvm/ADT/GraphTraits.h`
- Purpose: foundational generic graph-iteration contract used across LLVM algorithms.
- Important symbols: primary template `GraphTraits<GraphType>`, detection constant `GraphHasNodeNumbers`, marker wrapper `Inverse<GraphType>`, and helper range functions `nodes`, `inverse_nodes`, `children`, `inverse_children`, `children_edges`.
- Dependencies: relies on `STLExtras`/`iterator_range`; concrete graph support comes entirely from specializations provided elsewhere.
- Integration role: enables generic DFS/BFS/tree utilities to work over CFGs, dominator trees, cycle trees, and custom graph views without copying graph structure.
- Risks: missing specializations intentionally fail via `UnknownGraphTypeError`; numbering APIs are optional, so algorithms that rely on `getNumber`/`getMaxNumber` must ensure the specialization provides them.
- Study notes: the comments are the real spec here; many LLVM ADT algorithms assume this contract rather than specific graph classes.

## `sources/llvm-project/llvm/include/llvm/ADT/Hashing.h`
- Purpose: LLVM’s generic hashing utility layer, centered on opaque `hash_code`, ADL-based `hash_value`, and efficient byte-stream combination helpers.
- Important symbols: `hash_code`; overloads of `hash_value` for integers, pointers, pairs, tuples, strings, and `optional`; `hash_combine`; `hash_combine_range`; internal `hashing::detail::{combine_bytes,get_execution_seed,is_hashable_data,get_hashable_data}`.
- Dependencies: uses `xxh3` for byte hashing, ABI-breaking config for per-process seeding, byte-order helpers, ADL support, and `DenseMapInfo`.
- Integration role: shared infrastructure for hash-based containers and custom type hashing across LLVM; `DenseMapInfo<hash_code>` and `std::hash<hash_code>` make it interoperable with LLVM and STL containers.
- Risks: hash values are explicitly unstable across executions/builds; pointer hashing is address-based only; `is_hashable_data` assumes bitwise equality for integers/pointers and layout assumptions for `std::pair`; iterator-range hashing may allocate past the 256-byte stack buffer.
- Study notes: the recent implementation bias is “flatten then xxh3” rather than streaming; the comments around seeding and the `TODO` about seeded xxh3 matter if reproducibility or collision behavior is under study.

## `sources/llvm-project/llvm/include/llvm/ADT/ImmutableList.h`
- Purpose: persistent functional list with structural uniquing through a factory-managed `FoldingSet`.
- Important symbols: `ImmutableListImpl<T>` holds `Head` and `Tail`; `ImmutableList<T>` is the value-semantic wrapper with iterators and O(1) identity equality; `ImmutableListFactory<T>` owns allocation and uniquing, with `concat`, `add`, `emplace`, and `create`.
- Dependencies: `FoldingSet`, `BumpPtrAllocator`, and `DenseMapInfo`; `T` must be trivially destructible and profile-able with `FoldingSetNodeID::Add`.
- Integration role: provides cheap persistent list snapshots for analyses or symbolic data structures where sharing tails matters more than mutation.
- Risks: equality is only meaningfully O(1) because lists from one factory are uniqued; comparing across factories is warned against; allocator ownership is packed into a tagged `uintptr_t`, so lifetime discipline matters.
- Study notes: the API is intentionally pointer-like; most cost is shifted into factory lifetime and uniquing, not per-list destruction.

## `sources/llvm-project/llvm/include/llvm/ADT/ImmutableMap.h`
- Purpose: persistent map wrapper built on the immutable AVL tree infrastructure from `ImmutableSet.h`.
- Important symbols: `ImutKeyValueInfo` defines key/data extraction and profiling for `pair<Key,Val>`; `ImmutableMap` stores an intrusive refcounted tree root and exposes `Factory::add/remove`, `contains`, `lookup`, iterators, `getMaxElement`, and structural equality; `ImmutableMapRef` is a factory-bound lightweight variant.
- Dependencies: directly depends on `ImmutableSet.h` for `ImutAVLTree`, iterators, traits, and canonicalization support; also uses `FoldingSet` and allocator infrastructure.
- Integration role: supplies persistent associative maps for clients needing versioned snapshots without destructive updates; canonicalization can deduplicate structurally equal trees.
- Risks: `lookup` returns raw pointers into tree storage; manual retain/release helpers expose lifetime details; behavior/performance depends on whether `Factory` canonicalization is enabled.
- Study notes: most real complexity lives in the shared AVL tree implementation, so this file is best viewed as an adapter from tree primitives to map semantics.

## `sources/llvm-project/llvm/include/llvm/ADT/ImmutableSet.h`
- Purpose: core implementation of immutable AVL trees plus persistent set wrappers built on them.
- Important symbols: `ImutAVLTree` stores left/right children, intrusive refcount, cached digest, mutability/canonicalization flags, and value payload; `ImutAVLFactory` performs structural edits (`add`, `remove`, balancing, canonicalization, node recycling); iterators include generic and in-order traversal wrappers; traits `ImutProfileInfo`/`ImutContainerInfo` define profiling and comparison; `ImmutableSet` and `ImmutableSetRef` are the public containers.
- Dependencies: `DenseMap`, `FoldingSet`, `IntrusiveRefCntPtr`, `SmallVector`, `BumpPtrAllocator`, debug/error helpers. Canonicalization uses digest bucketing plus structural comparison.
- Integration role: this is the shared persistent-tree substrate used directly for sets and indirectly for maps; it offers cheap snapshotting, structural sharing, and optional canonical deduplication.
- Risks: the implementation mixes “mutable until escaped” nodes with immutable published nodes, so factory discipline is critical; digest collisions are resolved structurally but still add cost; manual `retain`/`release` paths and free-node recycling increase footgun potential if misused.
- Study notes: read `ImutAVLFactory::balanceTree`, `add_internal`, `remove_internal`, and `getCanonicalTree` to understand behavior; the public `ImmutableSet` API is small because almost all policy lives in traits/factory logic.

## `sources/llvm-project/llvm/include/llvm/ADT/IndexedMap.h`
- Purpose: simple dense index-based map from a key functor to a `SmallVector` slot.
- Important symbols: `IndexedMap<T, ToIndexT>`, default `detail::IdentityIndex`, `NullVal`, `grow`, `resize`, `inBounds`, and `operator[]`.
- Dependencies: only `SmallVector`/`STLExtras`; storage intentionally prefers `SmallVector<T,0>` over `std::vector`.
- Integration role: useful where keys already have compact integer identities and direct indexing is preferable to hashing or trees.
- Risks: `operator[]` is assertion-guarded rather than self-growing; callers must `grow()`/`resize()` first; “missing” is represented by `NullVal`, so the mapped type must tolerate that convention.
- Study notes: there is no erase or sparse optimization; this is a very lightweight utility for hot paths with dense indices.

## `sources/llvm-project/llvm/include/llvm/ADT/IntEqClasses.h`
- Purpose: equivalence-class structure for integers `0..N-1`, with editable and compressed phases.
- Important symbols: `EC` stores either leader links or final class IDs; `NumClasses` distinguishes uncompressed vs compressed state; public API is `grow`, `clear`, `join`, `findLeader`, `compress`, `getNumClasses`, `operator[]`, `uncompress`.
- Dependencies: only `SmallVector` and compiler annotations in this header; implementations are out-of-line.
- Integration role: a compact union-find-like helper for passes that need to merge small integer domains and later freeze them into dense class numbers.
- Risks: several operations are only valid in the uncompressed state, while `operator[]` requires compressed state; comments imply the class leader is always the smallest member before compression.
- Study notes: because definitions are absent here, the key thing to retain is the two-phase model: mutable leader links first, immutable dense renumbering after `compress()`.

## `sources/llvm-project/llvm/include/llvm/ADT/IntervalMap.h`
- Purpose: coalescing interval map optimized for small key/value types, with inline storage for small cases and a custom B+-tree once it outgrows the root.
- Important symbols: traits `IntervalMapInfo` and `IntervalMapHalfOpenInfo`; implementation types `NodeBase`, `NodeSizer`, `NodeRef`, `LeafNode`, `BranchNode`, and `Path`; public `IntervalMap` root-mode switching (`root leaf` vs `branched`), iterators with in-place mutation, and `IntervalMapOverlaps` for overlap traversal between maps.
- Dependencies: `PointerIntPair`, `SmallVector`, bump/recycling allocators, and careful cache-line sizing. Node sizes are encoded in low pointer bits, relying on cache-line alignment.
- Integration role: provides compact interval storage with automatic coalescing and ordered compressed iteration, suited to register allocation/live-range style workloads where intervals dominate.
- Risks: inserts assume no conflicting overlaps except same-value coalescing; complexity is high around root branching/splitting, sibling redistribution, and iterator mutation; performance is tuned for small POD-like key/value sizes, and comments recommend `std::map` for large objects.
- Study notes: start with the public `insert`/`lookup`/iterator API, then read `LeafNode::insertFrom`, `branchRoot`, `splitRoot`, and iterator `overflow`/`treeErase`; `IntervalMapOverlaps` is a useful standalone utility layered on top of the iterator semantics.
