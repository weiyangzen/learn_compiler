## `sources/llvm-project/llvm/lib/CodeGen/LiveDebugValues/VarLocBasedImpl.cpp`
Purpose: implements the `VarLocBasedLDV` variant of `LiveDebugValues`, an optimistic dataflow pass that propagates post-regalloc variable locations across machine basic blocks and materializes new `DBG_VALUE` instructions where locations remain available.

Important symbols/configuration:
- `DEBUG_TYPE = "livedebugvalues"` and `STATISTIC(NumInserted, ...)`.
- `VarLoc` models one debug variable location state, including multi-location `DBG_VALUE_LIST` cases, entry-value variants, spill locations, wasm target-index locations, and the original `MachineInstr` to clone metadata from.
- `LocIndex` encodes `{location bucket, per-bucket index}` into a 64-bit ID; `kUniversalLocation` is the “every VarLoc appears here once” bucket used to deduplicate.
- `VarLocMap` maps `VarLoc <-> LocIndices`; `OpenRangesSet` tracks current live locations and separately tracks primary vs entry-value-backup ranges.
- Main transfer/dataflow methods are `process`, `join`, `transferDebugValue`, `transferRegisterDef`, `transferRegisterCopy`, `transferSpillOrRestoreInst`, `emitEntryValues`, `flushPendingLocs`, and `ExtendRanges`.

Dependencies:
- Heavily tied to `MachineFunction`/`MachineInstr`, `LexicalScopes`, `TargetInstrInfo`, `TargetRegisterInfo`, `TargetFrameLowering`, `TargetLowering`, and `DIExpression`.
- Uses `CoalescingBitVector` as the core sparse lattice/set representation.

Integration role:
- This is the concrete `LDVImpl` returned by `makeVarLocBasedLiveDebugValues()`.
- It bridges raw machine-location events after register allocation into propagated debug locations, including spill/restore/copy tracking and optional entry-value salvage.

Risks:
- Correctness depends on strict `LocIndex`/`VarLocMap` invariants, especially the assumption that the universal-location entry is present and ordered last.
- Entry-value backup handling is subtle; `removeEntryValue` and `cleanupEntryValueTransfers` must stay synchronized with transfer emission.
- Terminator bundles are explicitly skipped, so some spill-derived debug info is knowingly dropped there.
- Two transfer helpers return after the first handled candidate and include `FIXME` comments questioning that early exit.
- Memory-backed `DBG_VALUE` after regalloc is treated as unreachable here.

Study notes:
- Read the file in three layers: `VarLoc` representation, `OpenRangesSet` state transitions, then `ExtendRanges` worklist dataflow.
- The fragment-overlap precomputation (`OverlapMap`) is important because variable redefinitions erase overlapping fragments, not just exact fragment matches.
- The key mental model is “available expressions over machine locations,” but implemented as sparse sets of `VarLoc` IDs rather than direct register/spill facts.

## `sources/llvm-project/llvm/lib/CodeGen/LiveDebugVariables.cpp`
Purpose: implements the legacy `LiveDebugVariables` analysis that removes `DBG_VALUE`/`DBG_LABEL` instructions before register allocation, tracks variable locations through vregs, interval splitting, and spills, then re-emits debug instructions afterward.

Important symbols/configuration:
- `EnableLDV` command-line switch controls the whole pass.
- `STATISTIC(NumInsertedDebugValues, ...)` and `STATISTIC(NumInsertedDebugLabels, ...)`.
- `DbgVariableValue` is a compact interval-map payload: location numbers, indirect/list flags, and `DIExpression`. It deduplicates repeated locations and degrades 64+ unique locations to undef.
- `UserValue` owns per-variable-part location numbers plus a `LocMap` (`IntervalMap<SlotIndex, DbgVariableValue>`), and `UserLabel` tracks `DBG_LABEL`.
- `LiveDebugVariables::LDVImpl` manages collection, interval computation, regalloc updates (`splitRegister`, `splitPHIRegister`), and final emission.

Dependencies:
- Built on `LiveIntervals`, `SlotIndexes`, `VirtRegMap`, `MachineRegisterInfo`, `LexicalScopes`, `MachineDominatorTree`, and target instruction/register APIs.
- Uses `DebugVariable` identity keys plus DWARF/DIExpression metadata handling.

Integration role:
- Serves as LLVM’s classic debug-variable tracking pass around register allocation.
- Supports both normal variable-location mode and instruction-referencing mode: in instr-ref mode it mostly unlinks/stashes debug instructions and reinserts them later instead of tracking vreg locations through the full machinery.
- Provides both legacy pass-manager and new pass-manager entry points.

Risks:
- Partially overlapping fragments are explicitly not handled in `getUserValue`.
- Copy-based propagation skips subregister cases in `addDefsFromCopies`.
- Invalid `DBG_VALUE`s with dead or missing vreg intervals are converted to undef to avoid post-regalloc misplacement.
- Reinserting stashed debug instructions is best-effort when original slot positions disappear.
- `rewriteLocations` can collapse multiple vregs to one physical location, so expression/location-number remapping must remain consistent.

Study notes:
- The main flow is `collectDebugValues` -> `computeIntervals` -> regalloc-time `splitRegister` callbacks -> `emitDebugValues`.
- Distinguish location-number indirection from actual `MachineOperand`s; location numbers are what intervals carry, operands are rewritten later through `VirtRegMap`.
- `UserValue` equivalence classes are built by shared virtual registers, which is why `virtRegToEqClass` exists alongside `userVarMap`.

## `sources/llvm-project/llvm/lib/CodeGen/LiveInterval.cpp`
Purpose: implements the core `LiveRange`/`LiveInterval` data structures and update algorithms used by register allocation, coalescing, and debug tracking.

Important symbols/configuration:
- `CalcLiveRangeUtilBase` plus vector/set specializations centralize live-range mutation logic for both `segments` storage modes.
- Core mutators include `createDeadDef`, `extendInBlock`, `addSegment`, `removeSegment`, `join`, `MergeSegmentsInAsValue`, and `MergeValueNumberInto`.
- `LiveRangeUpdater` is an incremental merge helper with explicit dirty-state invariants.
- `ConnectedVNInfoEqClasses` classifies connected value-number components and distributes them into split intervals.
- `LiveInterval::refineSubRanges`, `removeEmptySubRanges`, `computeSubRangeUndefs`, and `stripValuesNotDefiningMask` implement lane-mask/subregister handling.

Dependencies:
- Uses `SlotIndexes`, `MachineInstr`/`MachineOperand`, `MachineRegisterInfo`, `TargetRegisterInfo`, `LaneBitmask`, and coalescing helpers (`CoalescerPair`, `RegisterCoalescer`).
- Depends on `LiveRangeUtils.h` for updater support.

Integration role:
- This is the low-level interval algebra underneath `LiveIntervals`, `LiveIntervalCalc`, register coalescing, splitting, and any pass that queries or mutates live segments.
- `LiveDebugVariables` depends on these semantics when querying liveness and splitting variable locations.

Risks:
- Many methods assume strictly ordered, non-overlapping segments except where equal-value coalescing is allowed.
- The dual storage mode (`segments` vector vs `segmentSet`) means changes must preserve behavior across both implementations.
- `LiveRangeUpdater` correctness depends on nontrivial gap/spill invariants.
- Subrange refinement can intentionally leave invalid states for later verification if MIR is already bad.

Study notes:
- `overlaps` is intentionally copy-aware: some overlaps are tolerated when they occur at coalescable copy points.
- `VNInfo` lifetime is logical, not physical; dead values are marked unused and renumbered/compacted later.
- If this file feels sprawling, focus first on `createDeadDef`, `addSegment`, `join`, and `LiveRangeUpdater::add/flush`; those are the structural core.

## `sources/llvm-project/llvm/lib/CodeGen/LiveIntervalCalc.cpp`
Purpose: computes a `LiveInterval` from machine operands by creating minimal defs first and then extending them to uses, with optional subregister/lane tracking.

Important symbols/configuration:
- File-local `createDeadDef(...)` helper creates one-slot dead definitions at the instruction’s register slot.
- `LiveIntervalCalc::calculate` is the top-level entry: scan defs/reads, optionally refine/create subranges, remove empty subranges, then extend to uses.
- `constructMainRangeFromSubranges` rebuilds the main range after per-lane subranges are computed.
- `extendToUses` handles kill-flag clearing, PHI-operand placement at predecessor block ends, tied early-clobber uses, and lane filtering.

Dependencies:
- Depends on `MachineRegisterInfo`, `SlotIndexes`, `MachineDominatorTree`, `TargetRegisterInfo`, and `LaneBitmask`.
- Relies on other `LiveIntervalCalc` methods not shown here, especially `extend(...)` and the live-out map reset.

Integration role:
- This is the interval builder used by `LiveIntervals`; it produces the live ranges that later passes mutate or query.
- Its output directly feeds `LiveDebugVariables` vreg-liveness reasoning and the generic `LiveInterval` utilities in the adjacent file.

Risks:
- Subrange handling is easy to misread: partial defs can imply main-range uses while being excluded from specific subranges.
- Tied early-clobber handling is delicate because uses do not carry their own early-clobber flag.
- `extendToUses` clears kill flags up front, so later passes must reconstruct them.

Study notes:
- The visible algorithm is “defs first, uses second”; nothing here tries to infer defs from use-only liveness.
- PHI uses are modeled at predecessor end slots, which is a recurring LLVM live-range convention worth remembering.
- When subranges exist, the main range is not independently maintained; it is reconstructed from the lane-specific ranges.

## `sources/llvm-project/llvm/lib/CodeGen/LiveIntervalUnion.cpp`
Purpose: implements `LiveIntervalUnion`, a coalesced union of live segments used to represent interference sets such as physical-register occupancy or congruence classes during allocation/coalescing.

Important symbols/configuration:
- `unify` inserts each segment from a `LiveRange` into the union map.
- `extract` removes a virtual register’s segments and asserts the stored owner matches.
- `clearAllSegmentsReferencing` is a full sweep fallback by register identity.
- `Query::collectInterferingVRegs` lazily walks a queried live range against the union and accumulates distinct interfering virtual registers.
- `LiveIntervalUnion::Array` manages bulk allocation/reinitialization of multiple unions.

Dependencies:
- Uses `LiveInterval`/`LiveRange`, target register printing, and the internal segment map iterator API.

Integration role:
- This is a core regalloc-side interference structure rather than a debug-specific component.
- It complements `LiveInterval` by turning many intervals into a searchable occupancy map for one physreg/class bucket.

Risks:
- `unify` assumes inserted ranges do not create illegal overlaps; correctness relies on caller discipline.
- `extract` assumes exact consistency between the union and the provided range.
- `Query::isSeenInterference` and the stored interference vector are linear-scan optimized for “small result” cases, not large ones.
- `clearAllSegmentsReferencing` is O(all union segments).

Study notes:
- The query object is stateful and incremental: first call initializes iterators, later calls continue scanning.
- `Tag` increments on mutation and is typically used by clients for cache invalidation/version checks.
- This file is much smaller than the others; the main thing to learn is the overlap-walk in `collectInterferingVRegs`.
