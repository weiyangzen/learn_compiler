## `sources/llvm-project/llvm/lib/CodeGen/InlineSpiller.cpp`
- Purpose: implements LLVM’s inline register spiller, rewriting `MachineFunction` directly to insert reloads/spills, try rematerialization, fold stack traffic into instructions, and post-optimize spills by hoisting/merging them.
- Important symbols: `InlineSpiller` owns per-spill state (`Edit`, `StackInt`, `StackSlot`, `Original`, `RegsToSpill`, `SnippetCopies`, `UsedValues`, `DeadDefs`); `HoistSpillHelper` tracks `MergeableSpills`, copied original intervals per stack slot, sibling vregs, and performs dominator/tree-frequency-guided spill hoisting. `RestrictStatepointRemat` gates conservative remat around `STATEPOINT`.
- Key logic: `collectRegsToSpill()` recognizes “snippet” siblings; `reMaterializeAll()`/`reMaterializeFor()` replace reloads with remats or folded loads when possible; `spillAroundUses()` rewrites uses/defs, coalesces existing stack ops, folds memory operands, inserts reload/spill instructions; `spillAll()` assigns stack slots, updates `LiveStacks`, removes dead defs/snippet copies; `postOptimization()` delegates to `hoistAllSpills()`.
- Dependencies: tightly coupled to `LiveIntervals`, `LiveRangeEdit`, `LiveStacks`, `VirtRegMap`, `LiveRegMatrix`, `MachineDominatorTree`, `MachineBlockFrequencyInfo`, `TargetInstrInfo`, `TargetRegisterInfo`, and statepoint helpers. Many operations update `LIS` maps immediately after MI mutation.
- Integration role: core of register allocation spill codegen via `createInlineSpiller`; also acts as a `LiveRangeEdit::Delegate` so hoisting/cloning can preserve physreg/stackslot assignment and clean `LiveRegMatrix`.
- Risks: correctness depends on exact slot-index maintenance, bundle handling, tied operands, subrange liveness, and stackslot/value equivalence assumptions; hoisting uses copied original intervals because originals may be deleted, so stale reasoning would be dangerous if updates are missed.
- Study notes: pay attention to the three optimization layers: snippet detection, rematerialization/folding, then frequency-based spill hoisting. The statistics counters reflect intended performance-sensitive behavior and are useful breadcrumbs for understanding pass outcomes.

## `sources/llvm-project/llvm/lib/CodeGen/InsertCodePrefetch.cpp`
- Purpose: machine-function pass that injects code-prefetch hints and marks prefetch targets using basic-block-section profile data.
- Important symbols: `getPrefetchTargetSymbolName()` builds the cross-module symbol name; `setPrefetchTargets()` groups target callsite indices by `UniqueBBID`; `insertPrefetchHints()` inserts target-specific prefetch instructions through `TargetInstrInfo::insertCodePrefetchInstr`.
- Dependencies: requires `BasicBlockSectionsProfileReaderWrapperPass`; relies on BB-section profile types (`CallsiteID`, `PrefetchHint`, `UniqueBBID`), `MachineFunction::setPrefetchTargets`, ELF symbol APIs (`MCSymbolELF`), and target hooks in `TargetInstrInfo`.
- Integration role: runs only when BB sections are in `List` mode and profile hash matches, preparing both machine IR and later `AsmPrinter` output by attaching prefetch-target metadata/symbols.
- ELF-specific behavior: when prefetch targets refer to functions not defined in the current module, it emits a weak fallback symbol immediately after the prefetch instruction so relocation remains valid and degrades to prefetching the next address.
- Risks: correctness depends on profile-reader consistency, callsite numbering within a block, and backend support for `insertCodePrefetchInstr`; if the target hook is absent or mismatched, this pass cannot realize hints.
- Study notes: the pass does two distinct jobs: annotate target positions for symbol emission, then insert use-site prefetch instructions sorted by per-block callsite index.

## `sources/llvm-project/llvm/lib/CodeGen/InterferenceCache.cpp`
- Purpose: provides lazy, per-basic-block interference summaries for a physical register across live interval unions, fixed regunit ranges, and register-mask clobbers.
- Important symbols: `InterferenceCache::get()` manages a 32-entry round-robin cache keyed by physreg; `Entry::revalidate()` refreshes LIU tags; `Entry::update()` computes `BlockInterference {First, Last}` for a block and may precompute subsequent blocks.
- Dependencies: uses `LiveIntervalUnion`, `LiveIntervals`, `SlotIndexes`, `MachineFunction`, `TargetRegisterInfo`, regunit iteration, and `MachineOperand::clobbersPhysReg` for regmask handling.
- Integration role: supports register allocation/scheduling queries that need fast answers about whether a physreg interferes in a block without rescanning all underlying unions every time.
- Performance design: `PhysRegEntries` is a calloc’ed sparse-index buffer sized to `TRI->getNumRegs()` to avoid repeated `SmallVector` clear/resize overhead on large register files.
- Risks: entry validity is tag-based, so callers depend on LIU tag discipline; `update()` mutates cached iterators incrementally via `PrevPos`, making ordering assumptions important for performance and subtle for debugging.
- Study notes: note the modeling choice for regmask interference: first clobber uses the regmask slot, last clobber is modeled as a dead-def slot (`getDeadSlot()`), so cursors expose a conservative interference interval.

## `sources/llvm-project/llvm/lib/CodeGen/InterferenceCache.h`
- Purpose: declares the interference cache API and its cursor-based query model.
- Important symbols: `InterferenceCache::Entry` stores per-physreg cached state, regunit iterators/tags, and per-block `BlockInterference`; `Cursor` is the public handle that pins an `Entry` via refcount and exposes `moveToBlock()`, `hasInterference()`, `first()`, `last()`.
- Dependencies: built on `LiveInterval`, `LiveIntervalUnion`, `SlotIndexes`, forward declarations for `LiveIntervals`, `MachineFunction`, and `TargetRegisterInfo`.
- Integration role: provides bounded-memory, reusable analysis storage for clients that need a small number of active physreg cursors; `getMaxCursors()` reflects the hard `CacheEntries = 32` limit.
- API behavior: `Cursor::setPhysReg()` releases the old entry before acquiring a new one so the system can safely sustain up to `CacheEntries` live cursors without deadlocking cache replacement.
- Risks: entries with active refs cannot be recycled; misuse by holding too many live cursors can exhaust the fixed pool. The cache is explicitly non-copyable and owns raw allocated `PhysRegEntries`.
- Study notes: header comments describe the data model well; the implementation relies on tag invalidation rather than eager recomputation, so “valid” means underlying LIU tags still match.

## `sources/llvm-project/llvm/lib/CodeGen/InterleavedAccessPass.cpp`
- Purpose: IR `FunctionPass`/new-PM pass that recognizes interleaved load/store patterns or explicit interleave/deinterleave intrinsics and lowers them into target-specific forms before CodeGen.
- Important symbols: `InterleavedAccessImpl` contains the transformation logic; `LowerInterleavedAccesses` is the global enable flag; helpers include `isDeInterleaveMask`, `isReInterleaveMask`, `getMask`, `getGapMask`, `tryReplaceExtracts`, and `replaceBinOpShuffles`.
- Key logic: `lowerInterleavedLoad()` validates load users as shuffle/extract/binop-shuffle patterns, optionally rewrites extracts/binops, derives factor/indices/masks, and calls `TargetLowering::lowerInterleavedLoad`; `lowerInterleavedStore()` similarly lowers shuffle-fed stores; intrinsic-specific paths handle `masked_*`/`vp_*` plus explicit interleave/deinterleave intrinsics.
- Dependencies: uses `DominatorTree`, `TargetLowering`, vector IR classes, `PatternMatch`, and interleave helpers from `llvm/CodeGen/InterleavedAccess.h`.
- Integration role: bridges IR shuffle patterns to backend-specific idioms that are hard to reconstruct from SelectionDAG/MIR alone; preserves CFG only.
- Risks: limited to fixed vectors in these paths, depends heavily on exact shuffle-mask recognition and dominance when rewriting extracts; `lowerInterleaveIntrinsic()` explicitly bails on gap-mask interleave-intrinsic lowering after possible prior IR edits.
- Study notes: `getMask()` is central for masked/vp support. It normalizes wide interleaved masks into per-lane masks plus a `GapMask` that encodes skipped fields, which then informs target lowering.

## `sources/llvm-project/llvm/lib/CodeGen/InterleavedLoadCombinePass.cpp`
- Purpose: pre-pass that discovers leftover IR shuffle/load patterns representing interleaved loads and rewrites them into a wide-load-plus-shuffles form that `InterleavedAccessPass` can recognize.
- Important symbols: `InterleavedLoadCombineImpl` orchestrates discovery and replacement; `VectorInfo` models each vector’s loaded element offsets, source loads/instructions, base pointer, and final shuffle; `Polynomial` proves relative address relationships through arithmetic/GEP chains.
- Key logic: `VectorInfo::compute*` recursively abstracts shuffles, bitcasts, and loads into per-element polynomials; `findPattern()` groups compatible `VectorInfo` lines by factor/base pointer/block; `combine()` checks deadness, MemorySSA dominance, dominator constraints, and target cost before inserting a wide aligned load and replacement shuffles.
- Dependencies: requires `MemorySSA`, `MemorySSAUpdater`, `DominatorTree`, `TargetTransformInfo`, `TargetLowering`, `TargetPassConfig`, `DataLayout`, and optimization remarks.
- Integration role: intended to run immediately before `InterleavedAccessPass`; it leaves old instructions dead rather than erasing them directly, relying on later cleanup.
- Risks: address proof machinery is intentionally conservative and can become undefined if arithmetic stops matching supported forms; transform is rejected if any intermediate instruction has outside uses or if target interleaved cost is not strictly better.
- Study notes: the `Polynomial` comments are unusually detailed and explain the soundness assumptions behind offset reasoning. This file is more about proving legality/cost than directly emitting target-specific operations.

## `sources/llvm-project/llvm/lib/CodeGen/IntrinsicLowering.cpp`
- Purpose: default implementation for lowering unsupported LLVM intrinsics into IR sequences or external libcalls.
- Important symbols: `ReplaceCallWith()` materializes or reuses an external declaration with a type matching actual lowered operands; `LowerBSWAP`, `LowerCTPOP`, `LowerCTLZ` emit canonical IR expansions; `IntrinsicLowering::LowerIntrinsicCall()` dispatches per intrinsic; `LowerToByteSwap()` canonicalizes a suitable call to `llvm.bswap`.
- Dependencies: pure IR-layer code using `Module`, `IRBuilder`, `DataLayout`, `Intrinsic` declarations, and constant/type utilities.
- Integration role: fallback lowering path for targets that do not custom-lower particular intrinsics; converts memory intrinsics to libcalls, math intrinsics to `libm`-style calls, and some target-unsupported intrinsics to constants or no-ops.
- Behavior highlights: strips `expect`, debug, annotation, assume/lifetime-like intrinsics; warns and substitutes defaults for unsupported stack/frame/counter intrinsics; rewrites `cttz` via `ctpop(~x & (x-1))`.
- Risks: this is intentionally generic, so generated libcalls/prototypes may be less optimal than target-specific lowering; some unsupported intrinsic fallbacks degrade semantics to safe defaults with warnings rather than preserving hardware behavior.
- Study notes: the file shows older-style IR lowering patterns and is useful for understanding LLVM’s minimum semantic expansion for common intrinsics when no backend support exists.

## `sources/llvm-project/llvm/lib/CodeGen/JMCInstrumenter.cpp`
- Purpose: module pass implementing Just My Code instrumentation by inserting entry calls to `__CheckForDebuggerJustMyCode` and defining fallback machinery.
- Important symbols: `getFlagName()` deterministically hashes debug-info file paths into per-source flag symbol names; `attachDebugInfo()` adds debug metadata to the generated flag global; `createDefaultCheckFunction()` builds the dummy implementation; `runImpl()` instruments each defined function with a `DISubprogram`.
- Dependencies: uses debug metadata (`DISubprogram`, `DIBuilder`, `DICompileUnit`), target triple inspection, COMDAT/linker option helpers, and module utilities like `appendToUsed`.
- Integration role: runs at module level and emits both data (`.msvcjmc` or `.data.just.my.code`) and callsites, plus platform-specific fallback linkage so binaries remain linkable without an external JMC runtime.
- Platform behavior: on MSVC it emits `llvm.linker.options` with `/alternatename` and keeps a COMDAT default function; on ELF it renames the default function to `__CheckForDebuggerJustMyCode` and marks it weak.
- Risks: instrumentation is keyed off presence of `DISubprogram`; missing or normalized-path-varying debug info changes flag symbol names. The pass asserts unsupported triples and assumes it is not run twice on MSVC.
- Study notes: the path normalization and hash-based symbol naming are central, because debugger/runtime coordination depends on stable per-file flag names rather than per-function state.

## `sources/llvm-project/llvm/lib/CodeGen/KCFI.cpp`
- Purpose: machine pass lowering KCFI indirect-call checks by inserting target-specific machine instructions before indirect calls carrying a CFI type.
- Important symbols: `KCFI::run()` gates on module flag `"kcfi"` and scans machine instructions; `emitCheck()` calls `TargetLowering::EmitKCFICheck`, clears the original call’s CFI type, and bundles check+call.
- Dependencies: requires `TargetInstrInfo`, `TargetLowering`, machine bundling utilities, and module flags from IR `Module`.
- Integration role: late machine-level hardening pass. It delegates the architecture-specific check sequence entirely to the backend and then freezes the pair via bundling to avoid later accidental separation/modification.
- Risks: bundled calls are only supported if the call is the first instruction in the bundle; otherwise the pass reports a fatal error. Correctness also depends on targets unfolding memory operands as needed inside `EmitKCFICheck`.
- Study notes: the pass itself is small; most semantics live in the target hook and the `CFIType` metadata already attached to the machine call.

## `sources/llvm-project/llvm/lib/CodeGen/LatencyPriorityQueue.cpp`
- Purpose: implements a scheduler priority queue that prefers nodes on long critical paths and nodes whose scheduling unlocks other nodes.
- Important symbols: `latency_sort::operator()` orders by `isScheduleHigh`, then computed latency (`getLatency`), then `getNumSolelyBlockNodes`, then node number for stability; `LatencyPriorityQueue::getSingleUnscheduledPred`, `push`, `scheduledNode`, `AdjustPriorityOfUnscheduledPreds`, `pop`, and `remove` implement queue maintenance.
- Dependencies: relies on `SUnit`, `SDep`, and `ScheduleDAG` scheduling infrastructure.
- Integration role: one concrete `SchedulingPriorityQueue` strategy for top-down instruction scheduling, tuned to reduce critical-path length while modestly considering immediate unlock potential.
- Behavior detail: `push()` precomputes how many successor nodes this SUnit solely blocks; `scheduledNode()` triggers reprioritization of successors’ unique remaining predecessors.
- Risks: queue operations are linear scans over `std::vector<SUnit*>`, so this is simple rather than asymptotically optimal; scheduling quality hinges on latency/blocking metrics supplied elsewhere.
- Study notes: the heuristic layering is explicit and short. This is a good entry point for understanding classic LLVM machine-scheduler priority selection.

## `sources/llvm-project/llvm/lib/CodeGen/LazyMachineBlockFrequencyInfo.cpp`
- Purpose: provides a lazy alternative to `MachineBlockFrequencyInfo`, only computing MBFI when a client actually asks for it.
- Important symbols: `calculateIfNotAvailable()` first reuses an existing `MachineBlockFrequencyInfoWrapperPass` if present, else constructs missing dependencies on demand (`MachineDominatorTree`, `MachineLoopInfo`) and computes `OwnedMBFI`; `releaseMemory()` clears cached owned analyses.
- Dependencies: requires `MachineBranchProbabilityInfo`; optionally consumes or synthesizes `MachineLoopInfo` and `MachineDominatorTree`.
- Integration role: analysis pass for clients that may not always need machine block frequencies, reducing unnecessary compile-time cost in pipelines where MBFI is rarely queried.
- Risks: on-demand construction means hidden analysis cost can appear at first query site; preservation assumptions matter because cached owned analyses are local to the pass instance and reset in `releaseMemory()`.
- Study notes: `runOnMachineFunction()` merely captures `MF`; all real work is deferred. This file is mostly lifecycle/analysis plumbing rather than algorithmic MBFI computation.

## `sources/llvm-project/llvm/lib/CodeGen/LexicalScopes.cpp`
- Purpose: analysis that reconstructs lexical scope trees and instruction ranges from machine instruction debug locations, then answers scope/block dominance queries for debug-related passes.
- Important symbols: `initialize()` maps `DISubprogram` to `Function`; `scanFunction()` drives extraction and range assignment; `extractLexicalScopes()` partitions non-meta instructions into same-`DILocation` ranges; `getOrCreateRegularScope`, `getOrCreateInlinedScope`, `getOrCreateAbstractScope` build scope objects; `constructScopeNest()` assigns DFS numbers; `dominates()` caches dominated MBB sets per `DILocation`.
- Dependencies: uses `MachineFunction`, `MachineInstr`, `DILocation`, `DILocalScope`, `DISubprogram`, and `DILexicalBlockBase`.
- Integration role: supports later debug info preservation/value-tracking passes by giving a machine-level mapping from instructions and blocks to lexical scopes, including inline scopes and abstract scopes.
- Behavior detail: `skipUnit()` suppresses all work for `NoDebug` compile units; lexical-block-file wrappers are normalized away via `getNonLexicalBlockFileScope()`.
- Risks: scope ranges are reconstructed from changes in `DebugLoc`, so irregular or missing debug locations reduce precision. Dominance answers for a `DILocation` are cached using block sets that include subscopes.
- Study notes: the separation between regular, inlined, and abstract scope maps is important. The DFS numbering exists for lexical-scope dominance relationships inside the reconstructed tree, not CFG dominance.

## `sources/llvm-project/llvm/lib/CodeGen/LibcallLoweringInfo.cpp`
- Purpose: initializes and exposes runtime-libcall lowering choices for a target/subtarget, with both new-PM and legacy pass wrappers.
- Important symbols: `LibcallLoweringInfo` constructor scans all `RTLIB::libcall_impls()` and records the first available implementation per abstract `RTLIB::Libcall`, then calls `Subtarget.initLibcallLoweringInfo(*this)` for target customization; `LibcallLoweringModuleAnalysis` and `LibcallLoweringInfoWrapper` provide pass-manager integration.
- Dependencies: relies on `RuntimeLibcallsInfo`, `TargetSubtargetInfo`, `TargetMachine`, and LLVM analysis invalidation/preservation plumbing.
- Integration role: centralizes the mapping from abstract runtime operations to concrete library implementations available for the current module/target, so later lowering code can query a prepared table instead of rediscovering availability.
- Risks: the constructor explicitly uses a “first available wins” policy marked as a FIXME, so ordering of available implementations can matter until generated predicates replace this hack.
- Study notes: most of this file is analysis-wrapper infrastructure. The real semantic choice is the availability scan plus target hook refinement through `initLibcallLoweringInfo()`.
