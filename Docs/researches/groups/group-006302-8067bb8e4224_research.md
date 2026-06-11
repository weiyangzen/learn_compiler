## `sources/llvm-project/llvm/lib/CodeGen/Rematerializer.cpp`
- Purpose: implements MIR-level, target-independent rematerialization by modeling rematerializable virtual registers as a dependency DAG rooted in single-def machine instructions and cloning defs into selected regions/positions.
- Important symbols: `isIdenticalAtUse` checks VNInfo/subrange identity at use sites; `getRegDependency` filters virtual read operands; `rematerializeToRegion`/`rematerializeToPos` recursively rematerialize dependency chains; `transferUser*` rewrites users and dependency metadata; `updateLiveIntervals` rebuilds/splits LIS entries after edits.
- Analysis/build phase: `analyze()` maps instructions to user-supplied regions, scans all vregs, and `addRegIfRematerializable()` admits only single-def virtual regs whose defining MI is `TII.isReMaterializable`, fully region-contained, and only depends on safe operands.
- Integration role: sits on top of `LiveIntervals`, `MachineRegisterInfo`, `TargetInstrInfo`, and `TargetRegisterInfo`; updates actual MIR plus internal origin/remat bookkeeping, and provides `Rollbacker` support to reconstruct deleted originals and transfer users back.
- Risks: correctness depends on valid non-overlapping regions, one-def virtual registers, accurate LIS state, and the assumption that dependency graphs are acyclic; many paths mutate region starts, use maps, and intervals together, so missed `LISUpdates` or broken dependency links would desynchronize state.
- Study notes: focus on the lifecycle of a `Reg` entry (`analyze` → remat/rewrite → `updateLiveIntervals` → deletion/rollback), and on how origin/rematerialization links are maintained separately from MIR register numbers.

## `sources/llvm-project/llvm/lib/CodeGen/RemoveLoadsIntoFakeUses.cpp`
- Purpose: late MIR cleanup pass that removes reloads whose only meaningful consumers are `FAKE_USE` debug-preservation instructions, on the basis that the spilled value remains recoverable from the stack.
- Important symbols: `RemoveLoadsIntoFakeUses::run`, legacy/new PM wrappers, `NumLoadsDeleted`/`NumFakeUsesDeleted`; reverse walk per block tracks `RegFakeUses` plus `LiveRegUnits` for physreg liveness.
- Dependencies/configuration: requires `MF.useDebugInstrRef()` and `MF.hasFakeUses()`, preserves CFG, and declares `NoVRegs`; uses `MachineInstr::getRestoreSize(TII)` to identify reloads of spilled registers.
- Integration role: designed to run immediately before `LiveDebugValues`; it intentionally does not run for VarLoc-based LDV because removing restored values could invalidate DBG_VALUEs there.
- Risks: logic is physreg-oriented and relies on late-regalloc invariants; it only deletes reloads when at least one matching `FAKE_USE` is present, leaving other dead reloads untouched by design to avoid unrelated side effects.
- Study notes: the key subtlety is that `FAKE_USE`s are tracked separately from `LivePhysRegs`, so a reload live only for fake uses looks dead to normal liveness and becomes deletable.

## `sources/llvm-project/llvm/lib/CodeGen/RemoveRedundantDebugValues.cpp`
- Purpose: removes redundant post-regalloc `DBG_VALUE` machine instructions within a basic block using two local scans with different redundancy notions.
- Important symbols: `reduceDbgValsBackwardScan` removes earlier duplicates inside consecutive DBG_VALUE runs; `reduceDbgValsForwardScan` removes later duplicates until the tracked location register is clobbered; stats are split into `NumRemovedBackward` and `NumRemovedForward`.
- Dependencies: works on `MachineFunction`/`MachineBasicBlock`, consults `TargetRegisterInfo` for clobber detection, and keys tracked values by `DebugVariable` plus expression/inlined-at context.
- Integration role: legacy and new PM pass wrappers skip functions without debug info or with `DICompileUnit::NoDebug`; CFG is preserved.
- Risks: intentionally limited to `DBG_VALUE`; `DBG_VALUE_LIST` causes tracking to be dropped rather than modeled, non-register locations are conservatively untracked, and the forward scan mutates the `DenseMap` while iterating, so this logic is delicate to maintain.
- Study notes: read the file as two complementary cleanups: backward scan compresses adjacent debug streams, forward scan removes re-statements of the same variable location across ordinary code until clobber.

## `sources/llvm-project/llvm/lib/CodeGen/RenameIndependentSubregs.cpp`
- Purpose: splits a virtual register with independent subregister live components into multiple vregs, reducing artificial interference caused by unrelated sublane lifetimes sharing one register number.
- Important symbols: `findComponents` builds connected components per subrange via `ConnectedVNInfoEqClasses` and merges them across operands with `IntEqClasses`; `rewriteOperands`, `distribute`, and `computeMainRangesFixFlags` then rewrite MIR and rebuild intervals.
- Dependencies: requires `LiveIntervals`, `SlotIndexes`, subregister liveness in `MachineRegisterInfo`, target lane masks via `TargetRegisterInfo`, and helper utilities such as `DistributeRange` and `findPHICopyInsertPoint`.
- Integration role: preserves CFG, `LiveIntervals`, and `SlotIndexes` after updating them in place; the pass iterates existing vregs only, assuming newly created ones cannot need further splitting.
- Risks: correctness is tightly coupled to lane-mask reasoning, PHI/live-in repair with inserted `IMPLICIT_DEF`s, and post-rewrite undef/dead flag fixes; tied operands require iterator restart because MRI operand iterators are invalidated by rewriting.
- Study notes: the central idea is “equivalence classes of value-number components across subranges,” not just disconnected segments in one range; the main range is reconstructed from subranges after all rewrites.

## `sources/llvm-project/llvm/lib/CodeGen/ReplaceWithVeclib.cpp`
- Purpose: replaces vector LLVM intrinsic calls with calls to target vector-library entry points described by `TargetLibraryInfo`/VFABI.
- Important symbols: `getTLIFunction` creates or reuses external decls and appends them to `llvm.compiler.used`; `replaceWithTLIFunction` preserves operand bundles, fast-math flags, and calling convention; `replaceWithCallToVeclib` performs intrinsic/type/VFABI matching.
- Dependencies/configuration: relies on `TargetLibraryInfo` vector mappings, `VFABIDemangler`, overload-name reconstruction via `Intrinsic::getName`, and vector shape checks across return type and operands.
- Integration role: function pass for both PMs; when changed it preserves CFG plus several analyses (`TargetLibrary`, `ScalarEvolution`, `LoopAccess`, `DemandedBits`, `ORE`).
- Risks: replacement is intentionally conservative; mismatched vector widths, unsupported masked/global-predicate shapes, or VFABI type mismatches abort replacement. It only handles intrinsics returning `void` or vectors.
- Study notes: the critical path is scalar intrinsic name reconstruction → `TLI.getVectorMappingInfo` lookup → VFABI demangling/revalidated operand shape → synthesized library call.

## `sources/llvm-project/llvm/lib/CodeGen/ResetMachineFunctionPass.cpp`
- Purpose: fallback pass for failed GlobalISel that resets a `MachineFunction` to an initial state so another backend pipeline can retry selection.
- Important symbols: `ResetMachineFunction` pass fields `EmitFallbackDiag` and `AbortOnFailedISel`; `runOnMachineFunction` clears virtual register types on scope exit, checks `hasFailedISel`, optionally aborts, and either resets properties or fully `MF.reset()`s and reinitializes target-specific state.
- Dependencies: uses `MachineFunction` properties, `MachineRegisterInfo`, target callbacks, `StackProtector` preservation, and `DiagnosticInfoISelFallback` for optional diagnostics.
- Integration role: intended as a pipeline bridge when GlobalISel fails; the empty-function fast path only clears the failed property to avoid teardown cost.
- Risks: this pass deliberately mutates broad per-function backend state; any analysis not rebuilt later would be stale. The scope-exit type clearing happens regardless of success/failure path.
- Study notes: distinguish the two reset modes: metadata/property-only for empty `MF`, full backend object reset plus target reinit otherwise.

## `sources/llvm-project/llvm/lib/CodeGen/SafeStack.cpp`
- Purpose: implements SafeStack IR transformation by separating provably safe stack objects from unsafe ones, explicitly allocating/managing the unsafe stack through runtime/target hooks.
- Important symbols: `IsSafeStackAlloca` performs use-graph safety classification; `findInsts` collects unsafe static/dynamic allocas, byval args, returns, and restore points; `moveStaticAllocasToUnsafeStack`, `createStackRestorePoints`, and `moveDynamicAllocasToUnsafeStack` rewrite stack usage; `TryInlinePointerAddress` opportunistically inlines unsafe-stack-pointer accessor calls.
- Dependencies/configuration: heavy use of `TargetLoweringBase`, `LibcallLoweringInfo`, `ScalarEvolution`, `DomTreeUpdater`, `StackLifetime`, debug info rewriting helpers, and runtime libcalls. Hidden flags `safestack-use-pointer-address` and `safe-stack-coloring` change implementation strategy.
- Integration role: function pass for both PMs; runs only on functions with `Attribute::SafeStack`, emits stack protector checks for protected functions, updates `unsafe_stack_ptr` on entry/exit/restore points, and annotates frame size metadata.
- Risks: safety analysis is conservative but local; escaping/stored pointers, unknown memintrinsics, scalable accesses, returns, setjmp/landingpad paths, and `gcroot` all force unsafe behavior or fatal errors. The transform also rewrites debug metadata and lifetime markers, so mismatches can affect debuggability.
- Study notes: read it in three phases: classify objects, lay out/rewrite unsafe static frame, then rewrite dynamic allocas and restore semantics. `ScalarEvolution` range checks are the core proof mechanism for “safe” accesses.

## `sources/llvm-project/llvm/lib/CodeGen/SafeStackLayout.cpp`
- Purpose: computes concrete offsets for unsafe-stack objects, optionally reusing frame regions when lifetimes do not overlap.
- Important symbols: `StackLayout::addObject`, `layoutObject`, `computeLayout`, `AdjustStackOffset`, and debug-only `print`; hidden flag `safe-stack-layout` can disable reuse/coloring and force simple bump allocation.
- Dependencies: operates on `StackLifetime::LiveRange`, `Align`, and opaque `Value*` handles supplied by the caller.
- Integration role: used by `SafeStack.cpp` to place stack guard slots, unsafe byval copies, and unsafe allocas while honoring alignment and lifetime overlap.
- Risks: algorithm is greedy and mutates region partitions incrementally; comments explicitly require the first object to stay at offset 0 for stack protector handling, so alternative algorithms must preserve that invariant or update callers.
- Study notes: the interesting mechanism is region splitting plus live-range joining, not a full interval-coloring solver; disabled layout mode also disables coloring benefits.

## `sources/llvm-project/llvm/lib/CodeGen/SafeStackLayout.h`
- Purpose: declares the `llvm::safestack::StackLayout` helper used to model unsafe-stack frame regions and object offsets.
- Important symbols: internal `StackRegion` and `StackObject` records; public `addObject`, `computeLayout`, `getObjectOffset`, `getObjectAlignment`, `getFrameSize`, `getFrameAlignment`, and `print`.
- Dependencies: `DenseMap`, `SmallVector`, `StackLifetime::LiveRange`, and `Align`.
- Integration role: provides a small stateful API for SafeStack’s layout pass; callers treat `Value*` only as opaque keys to retrieve computed offsets later.
- Risks: getters are non-const and assume objects were previously inserted/computed; no validation or ownership semantics are exposed in the interface.
- Study notes: this header is intentionally narrow; most behavior and invariants live in `SafeStackLayout.cpp`.

## `sources/llvm-project/llvm/lib/CodeGen/SanitizerBinaryMetadata.cpp`
- Purpose: machine-level pass that augments `pcsections` function metadata with stack-argument size information for sanitizer binary metadata, specifically when the UAR feature bit is enabled.
- Important symbols: `MachineSanitizerBinaryMetadata::run`, legacy/new PM wrappers, constants from `Transforms/Instrumentation/SanitizerBinaryMetadata.h`, and the fixed-object scan over `MachineFrameInfo`.
- Dependencies: reads and rewrites IR `Function` metadata from a `MachineFunctionPass`, using `MDBuilder`, `IRBuilder`, and `MachineFrameInfo` fixed object offsets/sizes/alignments.
- Integration role: bridges late machine-frame layout information back into IR metadata consumed by sanitizer tooling; comments note this is architecturally awkward and should probably be a `FunctionPass`.
- Risks: the pass always returns `false` even after updating metadata, so pass managers see no change; correctness also assumes a specific `pcsections` metadata shape (`AuxMDs` currently containing only features).
- Study notes: the actual computation is simple: max end offset across fixed objects, rounded up to max alignment, then set `UARHasSize` and append the size field.

## `sources/llvm-project/llvm/lib/CodeGen/ScheduleDAG.cpp`
- Purpose: core implementation for scheduling DAG infrastructure: `ScheduleDAG`, `SUnit`, dependency manipulation, topological-order maintenance, and reverse-DFS subtree/ILP support.
- Important symbols: `SUnit::addPred/removePred`, depth/height invalidation and recomputation, `ScheduleDAGTopologicalSort`’s online order maintenance (`InitDAGTopologicalSorting`, `AddPred`, `DFS`, `Shift`, `IsReachable`), and `SchedDFSResult::compute/scheduleTree`.
- Dependencies: machine scheduling relies on `MachineFunction`, `TargetInstrInfo`, `TargetRegisterInfo`, hazard recognizers, and generic graph/debug support.
- Integration role: this is the reusable substrate under concrete schedulers; it tracks dependency counts, critical-path metrics, cycle detection, and optional debug dumps/graph views.
- Risks: many counters and cached metrics are manually maintained and easy to desynchronize; topological reachability caches only negative results because clients may remove preds without notifying the sorter.
- Study notes: separate the concerns: `SUnit` is local node bookkeeping, `ScheduleDAGTopologicalSort` is incremental cycle/order maintenance, and `SchedDFSResult` computes scheduling heuristics over data-edge subtrees.

## `sources/llvm-project/llvm/lib/CodeGen/ScheduleDAGInstrs.cpp`
- Purpose: builds a scheduling DAG over a machine basic block region by creating `SUnit`s for real instructions and adding register, memory, barrier, and debug-placement dependencies.
- Important symbols: `buildSchedGraph`, `initSUnits`, `addSchedBarrierDeps`, `addPhysRegDeps`/`addVRegDefDeps`/`addVRegUseDeps`, `Value2SUsMap` plus `reduceHugeMemNodeMaps`, `fixupKills`, and `addEdge/canAddEdge`.
- Dependencies/configuration: uses `LiveIntervals`, `RegPressureTracker`, `AAResults`, `MachineFrameInfo`, `PseudoSourceValue`, lane masks, `TargetSchedModel`, and hidden tuning flags such as `enable-aa-sched-mi`, `use-tbaa-in-sched-mi`, `dag-maps-huge-region`, and `dag-maps-reduction-size`.
- Integration role: this is the MI-level DAG construction engine for the machine scheduler; it also feeds pressure diffs, tracks debug values adjacent to scheduled instructions, and maintains a topological-sort helper for later edge additions.
- Risks: the file mixes many invariants: reverse region walk ordering, lane-mask-sensitive virtual-register bookkeeping, coarse fallback barriers when alias maps grow huge, and target-dependent physreg latency modeling. Bugs here can silently under- or over-constrain scheduling.
- Study notes: the memory-dependence design is key: identified objects map to per-value load/store chains, while unanalyzable or oversized cases collapse into barrier chains to cap compile-time cost.

## `sources/llvm-project/llvm/lib/CodeGen/ScheduleDAGPrinter.cpp`
- Purpose: provides DOT/Graphviz visualization support for `ScheduleDAG`.
- Important symbols: `DOTGraphTraits<ScheduleDAG *>` specializations for graph name, hidden-node filtering, edge coloring, node labels/attributes, and `ScheduleDAG::viewGraph` overloads.
- Dependencies: `GraphWriter`, `MachineFunction`, `ScheduleDAG`, raw stream support.
- Integration role: debug-only tooling for visualizing scheduling units and dependencies; custom graph features are delegated back to the concrete DAG.
- Risks: `viewGraph` is compiled out in release builds, and node hiding is heuristic (`NumPreds`/`NumSuccs` > 10), so visual output is intentionally incomplete for dense graphs.
- Study notes: mostly infrastructure glue; the behavior to remember is bottom-up rendering and dashed cyan/blue edge styling for artificial/control deps.

## `sources/llvm-project/llvm/lib/CodeGen/ScoreboardHazardRecognizer.cpp`
- Purpose: implements itinerary-based hazard recognition using rolling scoreboards of required and reserved functional units.
- Important symbols: constructor computes scoreboard depth and `MaxLookAhead` from itinerary stages; `getHazardType` probes future FU availability; `EmitInstruction` reserves units; `AdvanceCycle`/`RecedeCycle` slide the circular scoreboards; `atIssueLimit` enforces issue width.
- Dependencies: `InstrItineraryData`, `MCInstrDesc`, `InstrStage`, and `ScheduleDAG` for node/instruction access; enabled only when itinerary data is present and non-empty.
- Integration role: scheduler-side hazard recognizer for targets that still use itinerary tables rather than or in addition to more modern scheduling models.
- Risks: reservation is approximate because it only picks one free unit per cycle, not necessarily the same unit across a whole stage; negative `Stalls` handling for bottom-up scheduling and scoreboard-depth assertions are important edge cases.
- Study notes: distinguish `Required` vs `Reserved` FU conflicts: required stages conflict with both scoreboards, reserved stages only with required entries.
