## `sources/llvm-project/llvm/lib/CodeGen/ShadowStackGCLowering.cpp`
Purpose: lowers `llvm.gcroot` for functions using GC strategy `"shadow-stack"` into an explicit stack frame object plus linked-list push/pop on `llvm_gc_root_chain`.

Important symbols/config:
- `ShadowStackGCLoweringImpl`: module init plus per-function rewrite state (`Head`, `FrameMapTy`, `Roots`, `RootOffsets`).
- `doInitialization`: activates only if some function has `F.getGC() == "shadow-stack"`, builds abstract `gc_map` type, creates/repairs global `llvm_gc_root_chain`.
- `CollectRoots`: gathers `Intrinsic::gcroot` calls and orders metadata-bearing roots first so `FrameMap::Meta` can be truncated.
- `ComputeFrameLayout`: computes byte offsets for `[next ptr | map ptr | roots...]`, requiring fixed-size allocas.
- `GetFrameMap`: emits per-function constant global `__gc_<func>` describing frame size and root metadata count.
- `runOnFunction`: allocates a byte-array frame, stores map pointer, rewires root allocas to byte offsets, zeroes padding, pushes frame at entry, pops it on every escaping exit via `EscapeEnumerator`.

Dependencies/integration:
- Uses IR-level APIs, `DataLayout`, `DomTreeUpdater`, `CollectorMetadataAnalysis`, `EscapeEnumerator`.
- Provides both legacy `FunctionPass` and new PM `ShadowStackGCLoweringPass`.
- Preserves dominator info when possible.

Risks:
- Replaces original root allocas with raw pointer arithmetic into an `i8[]` frame; correctness depends on computed offsets/alignment and on consumers tolerating opaque-pointer slot addresses.
- Fatal error for variable-sized or scalable allocas referenced by `gcroot`.
- Appends globals during transformation; code comments note historical pass-pipeline concerns.

Study notes:
- Key semantic change is from “one alloca per root” to “single packed shadow frame”.
- Metadata truncation means null trailing metadata is intentionally omitted from the emitted frame map.
- Padding is explicitly zeroed for deterministic frame contents, not just semantic necessity.

## `sources/llvm-project/llvm/lib/CodeGen/ShrinkWrap.cpp`
Purpose: analyzes machine CFGs to move prologue/epilogue insertion away from entry/exit when safe and profitable.

Important symbols/config:
- `ShrinkWrapImpl` tracks `Save`/`Restore` candidate blocks plus analyses (`MDT`, `MPDT`, `MBFI`, `MLI`, `ORE`).
- `EnableShrinkWrapOpt` and `EnablePostShrinkWrapOpt` gate base and restore-splitting behavior.
- `useOrDefCSROrFI`: central classifier for instructions that force frame setup coverage; checks callee-saved regs, stack/frame pointer usage, frame indices, frame setup/destroy pseudos, indirect stack accesses.
- `updateSaveRestorePoints`: incrementally widens candidates to dominate/postdominate dirty blocks and pushes them out of loops.
- `performShrinkWrapping`: scans blocks in reverse postorder, rejects EH funclets/irreducible CFG issues, then frequency/target-validity adjusts candidates.
- `postShrinkWrapping`: optional CFG mutation that splits restore blocks to isolate dirty predecessors and shrink the save point further.

Dependencies/integration:
- Machine pass consuming dominance, post-dominance, loop, block frequency, register scavenging, target frame lowering, and optimization remark infrastructure.
- Writes chosen save/restore points into `MachineFrameInfo`.
- Legacy and new PM entrypoints exist; new PM always returns `PreservedAnalyses::all()` despite mutating `MachineFrameInfo`.

Risks:
- Safety relies on conservative heuristics rather than full dataflow; false positives are acceptable only if they prevent optimization, not misplace save/restore.
- Loop handling is intentionally conservative; irreducible CFGs and EH funclets bail out.
- Restore splitting mutates CFG and recalculates dom/postdom trees; incorrect predecessor rewriting would be structurally dangerous.
- Sanitizers and Windows CFI explicitly disable shrink wrapping in `isShrinkWrapEnabled`.

Study notes:
- The core invariant is balanced execution ordering: every path from `Save` reaches `Restore` before another `Save`, and vice versa.
- `useOrDefCSROrFI` is the function to study first; it defines what “frame-related operation” means for the whole pass.
- `postShrinkWrapping` is a second-stage optimization layered on top of an already valid or entry/return-based baseline.

## `sources/llvm-project/llvm/lib/CodeGen/SjLjEHPrepare.cpp`
Purpose: prepares IR for setjmp/longjmp-style exception handling by building per-function context, annotating call sites, and making unwind-live values spillable.

Important symbols/config:
- `SjLjEHPrepareImpl` caches the function-context struct layout and required runtime/intrinsic declarations.
- `doInitialization`: defines `FunctionContextTy` with fields for previous context, call-site number, exception data, personality, LSDA, and jmpbuf.
- `setupEntryBlockAndCallSites`: main transformation; collects invokes/returns/lpads, lowers args and unwind-live registers, allocates `fn_context`, stores personality/LSDA/frame/stack pointers, calls setup intrinsics, registers/unregisters context, and marks call sites.
- `insertCallSiteStore`: writes volatile call-site IDs into context field 1.
- `substituteLPadValues`/`setupFunctionContext`: replace `landingpad` result extraction with loads from SjLj exception data slots.
- `lowerIncomingArguments`: inserts no-op `select true, %arg, poison` copies so formal args are not live-out of entry.
- `lowerAcrossUnwindEdges`: demotes registers/PHIs live across unwind destinations to stack.

Dependencies/integration:
- Depends on target `SjLjDataSize`, EH intrinsics (`eh_sjlj_*`), `frameaddress`, `stacksave`, `stackrestore`, and runtime APIs `_Unwind_SjLj_Register/_Unregister`.
- Works at IR level before backend lowering; interacts with later DWARF/EH emission via explicit call-site markers.

Risks:
- Spill strategy is deliberately coarse: `DemoteRegToStack` reloads everywhere, not just on unwind paths.
- Volatile stores are used heavily for runtime-visible context fields; backend must preserve them.
- Functions without invokes are skipped entirely.
- Correctness assumes landing pad exception data lives in `__data[0/1]` with selector truncation to `i32`.

Study notes:
- This pass does not directly delete invokes here; instead it prepares surrounding state so backend SjLj lowering has the required metadata and stack materialization.
- Watch the distinction between IR-visible control flow and runtime unwinder-visible context updates.
- The `select` trick in `lowerIncomingArguments` is a useful pattern for creating a real SSA use/def boundary without semantic change.

## `sources/llvm-project/llvm/lib/CodeGen/SlotIndexes.cpp`
Purpose: builds and maintains linear slot-numbering for machine instructions/basic blocks, used by liveness and register-allocation infrastructure.

Important symbols/config:
- `SlotIndexesAnalysis` / `SlotIndexesWrapperPass`: analysis frontends.
- `SlotIndexes::analyze`: assigns monotonically increasing indices, skipping debug/pseudo instructions, recording MBB start/end ranges and MI-to-index mappings.
- `indexList`: ordered backing list of `IndexListEntry`; sentinel first, blank separators between blocks.
- `mi2iMap`, `MBBRanges`, `idx2MBBMap`: core lookup structures.
- `removeMachineInstrFromMaps`, `removeSingleMachineInstrFromMaps`: invalidate mappings while preserving bundle invariants.
- `renumberIndexes`: local re-spacing when insertions exhaust available gap; may fall back to `packIndexes`.
- `repairIndexesInRange`: incremental repair after edits inside an MBB.

Dependencies/integration:
- Used by many CodeGen analyses/passes, especially live intervals and splitting.
- New PM printer pass exposes debug output; legacy wrapper preserves all.

Risks:
- Debug/pseudo instructions intentionally lack slot numbers; clients must not assume every MI is indexed.
- Bundle handling is subtle: only first bundled instruction owns the index.
- Incremental repair logic is iterator-sensitive and assumes synchronized traversal between MBB instructions and index list.

Study notes:
- Slot numbering granularity is instruction-distance based (`SlotIndex::InstrDist`) with subslots layered on top elsewhere.
- Blank entries between blocks simplify representing block boundaries and insertion room.
- `repairIndexesInRange` is the most maintenance-heavy part; study it alongside mutation sites in other passes.

## `sources/llvm-project/llvm/lib/CodeGen/SpillPlacement.cpp`
Purpose: analyzes where a spilled value should stay in registers vs stack across CFG edge bundles using a Hopfield-network-style optimization.

Important symbols/config:
- `SpillPlacement::Node`: per-edge-bundle state with positive/negative bias, discrete output `Value ∈ {-1,0,1}`, weighted links to transparent bundles, and `mustSpill` logic.
- `setThreshold`: derives dead-zone threshold from entry frequency.
- `activate`: initializes active bundles; applies small negative bias to huge bundles to curb compile-time blowups.
- `addConstraints`, `addPrefSpill`, `addLinks`: build the optimization problem from per-block border constraints and transparent links.
- `scanActiveBundles`, `iterate`, `finish`: initialize, relax until stable or iteration cap, then write preferred-register bundles back into a `BitVector`.

Dependencies/integration:
- Requires `EdgeBundles` and `MachineBlockFrequencyInfo`.
- Provided as legacy wrapper and new-PM analysis; consumers query/result-copy the `SpillPlacement` object.

Risks:
- Converges only to a local minimum, not guaranteed global optimum.
- Large-bundle bias intentionally distorts the pure objective for compile-time reasons.
- `finish` reports `Perfect` only if every active node prefers register; callers must understand that stack choices can still be the intended optimum.

Study notes:
- The implementation encodes spill placement as binary-ish energy minimization, not as classic graph coloring.
- `Node::update` contains the practical decision rule: compare accumulated spill vs register support with a threshold dead zone.
- “Transparent” blocks become weighted links, while preference-bearing borders become node bias.

## `sources/llvm-project/llvm/lib/CodeGen/SplitKit.cpp`
Purpose: implements live-range split analysis and mutation utilities used by register allocation.

Important symbols/config:
- `InsertPointAnalysis`: caches per-block last legal split point, especially around EH pads and `INLINEASM_BR`.
- `SplitAnalysis::analyzeUses` / `calcLiveBlockInfo`: classify where a live interval is used, live-through, or has gaps; computes `UseBlocks`, `ThroughBlocks`, loop-IV heuristic.
- `SplitEditor`: performs edits via `LiveRangeEdit`, mapping parent values to new intervals, inserting copies/remats, and rewriting uses.
- Key editing primitives: `openIntv`, `enterIntv*`, `leaveIntv*`, `useIntv`, `overlapIntv`, `finish`.
- Value mapping machinery: `defValue`, `forceRecompute`, `transferValues`, `rewriteAssigned`, `extendPHIKillRanges`.
- Spill/complement policies: `SM_Partition`, `SM_Size`, `SM_Speed`; `hoistCopies` changes complement behavior materially.

Dependencies/integration:
- Tight coupling with `LiveIntervals`, `VirtRegMap`, `MachineDominatorTree`, `MachineLoopInfo`, `MachineBlockFrequencyInfo`, target copy/remat hooks, and subrange lane-mask logic.
- Used as a utility layer rather than a standalone pass.

Risks:
- Correctness depends on exact slot-index placement and PHI/live-in reconstruction; many routines assume same-block or same-parent-value invariants.
- Subregister/subrange handling is complex; partial-copy/remat bugs would silently corrupt liveness.
- Complement interval overlap modes trade simpler partitioning for fewer copies but more recomputation/hoisting complexity.

Study notes:
- Read in order: `SplitAnalysis` -> `SplitEditor` primitive operations -> `finish`.
- `defFromParent` is the central “materialize this value here” routine, deciding between rematerialization, copy, or `IMPLICIT_DEF`.
- The file mixes analysis and mutation; keep mental separation between “where could we split?” and “how do we rewrite intervals and code?”

## `sources/llvm-project/llvm/lib/CodeGen/SplitKit.h`
Purpose: declares the reusable analysis/editing API for live-range splitting.

Important symbols/config:
- `InsertPointAnalysis`: API for first/last legal insertion points in a block, with EH-aware behavior.
- `SplitAnalysis::BlockInfo`: summarizes one live block’s first/last use, first def, and live-in/live-out state.
- `SplitAnalysis` public queries: `getUseSlots`, `getUseBlocks`, `getThroughBlocks`, `looksLikeLoopIV`, `shouldSplitSingleBlock`, `getLastSplitPoint`.
- `SplitEditor` public editing API and `ComplementSpillMode` enum.
- Internal maps worth understanding from the interface: `RegAssign` maps slot ranges to interval indices; `Values` maps `(RegIdx, ParentVNI)` to simple/complex/forced state.

Dependencies/integration:
- Header ties together `LiveIntervals`, `LiveIntervalCalc`, `SlotIndexes`, machine CFG structures, and regalloc support classes.
- Serves as the contract used by regalloc implementations that want to split intervals without reproducing low-level SSA/liveness repair logic.

Risks:
- API is stateful: callers must respect `reset`/`openIntv`/`finish` sequencing.
- Many methods rely on the currently analyzed parent interval; misuse across intervals would be invalid.
- Complement interval semantics are nontrivial and materially change resulting liveness/copy patterns.

Study notes:
- This header is the best map of responsibilities before diving into `SplitKit.cpp`.
- The comments on `ComplementSpillMode` explain the main design tradeoff of the implementation.
- Public high-level helpers (`splitSingleBlock`, `splitLiveThroughBlock`, `splitRegInBlock`, `splitRegOutBlock`) encode common CFG splitting patterns.

## `sources/llvm-project/llvm/lib/CodeGen/StackColoring.cpp`
Purpose: merges non-overlapping stack slots using machine-level lifetime markers or first-use analysis to reduce frame size.

Important symbols/config:
- User flags: `DisableColoring`, `ProtectFromEscapedAllocas`, `LifetimeStartOnFirstUse`.
- `StackColoring::BlockLifetimeInfo`: per-block bitvectors for `Begin`, `End`, `LiveIn`, `LiveOut`.
- `collectMarkers`: scans `LIFETIME_START/END`, tracks interesting/conservative slots, handles first-use fallback, catch objects, `setjmp`, and multiple-marker conservatism.
- `calculateLocalLiveness`: forward dataflow over bitvectors.
- `calculateLiveIntervals`: converts block liveness plus start/end points into `LiveInterval`s and `LiveStarts`.
- `run`: drives marker collection, optional early exit, interval construction, optional invalidation of escaped allocas, greedy size-sorted merging, instruction/MMO/debug-info remapping, then marker removal.
- `remapInstructions`: updates frame indices, debug info, MMOs, underlying allocas, SSP layout, and Windows EH catch object frame indices.

Dependencies/integration:
- Machine pass requiring `SlotIndexes`; interacts with `MachineFrameInfo`, machine operands/MMOs, `PseudoSourceValueManager`, debug info, and WinEH metadata.
- Uses `LiveInterval` here as a convenient interval container, not as the main regalloc analysis.

Risks:
- First-use lifetime inference is more aggressive and can be unsound if uses escape marker regions; conservative-slot detection and `ProtectFromEscapedAllocas` are the safety valves.
- Greedy merge is pairwise and size-ordered, not globally optimal.
- IR-level alloca RAUW plus MMO alias-info stripping is invasive; preserving aliasing/debug correctness is a major concern.
- Empty or invalidated intervals are skipped, which may leave optimization opportunities on the table.

Study notes:
- The long file comment is essential; it explains why “first use” can improve coloring yet needs conservative fallback.
- Interference test is asymmetric on start points: merge allowed only if each interval is not live at the other’s possible start sites.
- The pass both optimizes and canonicalizes by always removing lifetime markers at the end.
