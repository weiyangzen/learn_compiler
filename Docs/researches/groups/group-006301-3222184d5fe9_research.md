## `sources/llvm-project/llvm/lib/CodeGen/RegisterCoalescer.cpp`
Purpose: core implementation of LLVM’s machine-level register coalescing pass. It removes/collapses copy-like instructions, merges `LiveInterval`s, repairs subregister liveness, and updates debug/PHI tracking after register rewrites. It serves both the legacy `MachineFunctionPass` (`RegisterCoalescerLegacy`) and the new PM entrypoint (`RegisterCoalescerPass::run`).

Important symbols/configuration:
- Global pass knobs via `cl::opt`: `EnableJoining`, `UseTerminalRule`, `EnableJoinSplits`, `EnableGlobalCopies`, `VerifyCoalescing`, plus compile-time throttles `LateRematUpdateThreshold`, `LargeIntervalSizeThreshold`, `LargeIntervalFreqThreshold`.
- `RegisterCoalescer` owns pass state: `MF/MRI/TRI/TII/LIS/SI/Loops`, worklists, deleted-instruction tracking, deferred interval updates, debug PHI maps, and class inflation candidates.
- `joinCopy()` is the main decision point: dead-copy elimination, undef-copy handling, reserved-physreg joining, interval joining, rematerialization fallback, commuting-copy elimination, partial redundancy removal, operand rewriting, shrink/cleanup, and hint updates.
- `JoinVals` encapsulates overlap/conflict analysis for value numbers during interval/subrange merge. Conflict modes (`CR_Keep`, `CR_Erase`, `CR_Merge`, `CR_Replace`, `CR_Unresolved`, `CR_Impossible`) are the key abstraction for understanding how overlapping defs are legalized.
- `joinVirtRegs()` and `joinReservedPhysReg()` implement the actual merge strategies for virtual-vs-virtual and virtual-to-reserved-physical cases.
- Debug-sensitive machinery: `buildVRegToDbgValueMap`, `checkMergingChangesDbgValues*`, and PHI tracking via `PHIValToPos` / `RegToPHIIdx`.

Dependencies:
- Heavy dependence on `LiveIntervals`, `LiveRange`, `SlotIndexes`, `MachineRegisterInfo`, `TargetRegisterInfo`, `TargetInstrInfo`, and `RegisterClassInfo`.
- Uses target hooks for legality/profitability: `TRI->shouldCoalesce`, register-class composition helpers, physreg/subreg mapping, and `TII` commuting/rematerialization support.
- Preserves/relies on loop depth and CFG analyses for block ordering and local-vs-global coalescing heuristics.

Integration role:
- Runs after SSA-based machine IR liveness is available and before/around register allocation stages that benefit from fewer copies and adjusted register classes.
- Mutates machine instructions, live intervals, subranges, debug locations, regalloc hints, and sometimes register classes (`recomputeRegClass`, inflation pass at end).
- Handles both local coalescing and global copy optimization, with special treatment for split-edge blocks and terminal-rule deprioritization.

Risks:
- Correctness is tightly coupled to `LiveIntervals`/`SlotIndexes`; stale maps or missed shrink/extend steps would create invalid liveness.
- Subregister handling is complex: partial copies, dead/undef lane pruning, `read-undef` flag repair, and main-range/subrange synchronization are common bug surfaces.
- Debug-info preservation is best-effort and explicitly marks some `DBG_VALUE`s undef when value identity cannot be proven.
- Compile-time control relies on heuristics (`LargeLIVisitCounter`, deferred updates, terminal rule); aggressive changes can regress compile time badly.

Study notes:
- Read in this order: `CoalescerPair::setRegisters` -> `joinCopy` -> `joinIntervals` -> `joinVirtRegs` -> `JoinVals::{mapValues,resolveConflicts,pruneValues,eraseInstrs}`.
- The file’s long mid-file comment documents the conflict taxonomy; it is the conceptual center of the implementation.
- A useful mental model: the pass is less “merge two intervals” and more “prove all overlapping defs can be rewritten, erased, or lane-pruned without breaking liveness/debug semantics”.

## `sources/llvm-project/llvm/lib/CodeGen/RegisterCoalescer.h`
Purpose: small interface/helper header for register coalescing. It defines `CoalescerPair`, the legality/canonicalization helper used by the implementation to reason about a copy and its prospective merged register.

Important symbols/configuration:
- `CoalescerPair` stores `DstReg`, `SrcReg`, `DstIdx`, `SrcIdx`, `Partial`, `CrossClass`, `Flipped`, and `NewRC`.
- `setRegisters(const MachineInstr *)` parses COPY/SUBREG_TO_REG-like moves into a normalized pair, handling virtual/physical asymmetry and computing the merged register class.
- `flip()` swaps source/destination when both are virtual.
- `isCoalescable(const MachineInstr *)` checks whether another move would become an identity copy under the current coalescing mapping.
- Query helpers (`isPhys`, `isPartial`, `isCrossClass`, `isFlipped`, getters) are used throughout `RegisterCoalescer.cpp`.

Dependencies:
- Forward-declares `MachineInstr`, `TargetRegisterClass`, `TargetRegisterInfo`; includes only `MachinePassManager.h` and `Register.h`.
- Depends conceptually on target subregister/class composition rules implemented by `TargetRegisterInfo`.

Integration role:
- Shared normalization layer between raw machine copies and higher-level coalescing logic.
- Encodes the “resulting register” contract that later join/remat/rewrite logic assumes.

Risks:
- The coalescer’s legality depends on `CoalescerPair` normalization being exact; mistakes here cascade into invalid interval joins.
- The asymmetric preference for representing `SrcReg` as the virtual register being removed, and preference for making `SrcReg` a subregister of `DstReg`, leaks into algorithm structure.

Study notes:
- This header is intentionally minimal, but `setRegisters`/`isCoalescable` define the semantic vocabulary used by the `.cpp`.
- When tracing bugs in coalescing decisions, start by checking how a copy is classified here before debugging deeper interval logic.

## `sources/llvm-project/llvm/lib/CodeGen/RegisterPressure.cpp`
Purpose: implementation of dynamic machine-instruction-level register pressure tracking. It computes current/max pressure by pressure set, tracks live-in/live-out sets, and supports speculative upward/downward pressure queries used by scheduling and heuristics.

Important symbols/configuration:
- Set-pressure helpers: `increaseSetPressure` / `decreaseSetPressure`.
- State/result types: `RegisterPressure`, `IntervalPressure`, `RegionPressure`, `PressureDiff`, `PressureDiffs`, `RegPressureDelta`, `LiveRegSet`.
- `RegPressureTracker` is the central engine. Key methods: `init`, `recede`, `advance`, `closeTop/Bottom/Region`, `initLiveThru`, `getUpwardPressureDelta`, `getMaxUpwardPressureDelta`, `getMaxDownwardPressureDelta`, `getUpwardPressure`, `getDownwardPressure`.
- `RegisterOperandsCollector` and `RegisterOperands` extract unique defs/uses/dead-defs, optionally lane-aware.
- Lane-sensitive helpers (`getLiveLanesAt`, `getLastUsedLanes`, `getLiveThroughAt`, `adjustLaneLiveness`) make subregister pressure tracking possible when `TrackLaneMasks` is enabled.

Dependencies:
- Strong reliance on `MachineRegisterInfo`, `TargetRegisterInfo`, `RegisterClassInfo`, and optionally `LiveIntervals`/`SlotIndexes` when `RequireIntervals` is true.
- Uses target pressure-set metadata (`MRI.getPressureSets`, `TRI->getNumRegPressureSets`, set names/weights/limits).

Integration role:
- Feeds scheduler and other heuristics with both exact tracked pressure and cheap speculative deltas.
- Abstracts over two modes: interval-based (`SlotIndex` boundaries) and region/block-iterator-based tracking.
- Bridges raw machine operands to target-defined pressure sets, including register units for physical registers.

Risks:
- Pressure correctness depends on subtle liveness conventions: dead defs, internal reads, subregister masks, last-use detection, and live-through estimation.
- Speculative bump methods intentionally leave tracker state inconsistent until restored; misuse would corrupt later queries.
- There is explicit fallback behavior for missing physical-register live ranges, especially relevant on targets with huge register files.

Study notes:
- Read `RegisterOperands::collect` and `adjustLaneLiveness` before `RegPressureTracker::{recede,advance}`; they explain what the tracker is actually consuming.
- The “fast” API is `PressureDiff`-based upward deltas; the “slow but exact/rechecking” APIs snapshot and recompute pressure.
- Lane-mask tracking materially changes semantics; many helper branches are only understandable if you keep “full-reg vs tracked subranges” separate.

## `sources/llvm-project/llvm/lib/CodeGen/RegisterScavenging.cpp`
Purpose: machine register scavenger implementation. It finds currently unused physical registers at a point in a basic block, or makes one available by spilling/restoring another register to an emergency slot.

Important symbols/configuration:
- `RegScavenger` methods: `init`, `enterBasicBlock`, `enterBasicBlockEnd`, `backward`, `isRegUsed`, `FindUnusedReg`, `getRegsAvailable`, `spill`, `scavengeRegisterBackwards`.
- `findSurvivorBackwards` searches backward for a physical register that survives longest without use/clobber, optionally respecting `RestoreAfter`.
- `scavengeVReg` and `scavengeFrameVirtualRegsInBlock` rewrite temporary frame-index-related virtual registers into scavenged physical registers within a block.
- Top-level helper `scavengeFrameVirtualRegs` processes the whole function and clears remaining vregs, marking `NoVRegs`.
- `ScavengerTest` is a standalone legacy pass for testing scavenging outside normal prolog/epilog insertion.

Dependencies:
- Uses `LiveRegUnits` for current physreg liveness, plus `MachineFrameInfo`, `TargetFrameLowering`, `TargetInstrInfo`, and `TargetRegisterInfo` for spill-slot selection and spill/reload emission.
- Relies on target hooks: `TRI->saveScavengerRegister`, `TRI->eliminateFrameIndex`, spill size/alignment queries, and allocation orders from register classes.

Integration role:
- Supports late codegen situations where a scratch physical register is needed after normal allocation assumptions are mostly fixed.
- Especially relevant for frame-index elimination and target-specific spill/reload lowering inside a single MBB.
- Operates locally within a block and assumes tight control over the inserted spill/reload sequence.

Risks:
- Strong single-basic-block assumptions: debug asserts require all defs/uses of scavenged vregs to stay within one MBB.
- Emergency spill-slot management is target-sensitive; failure to provide a valid slot or callback is fatal.
- The heuristic backward search is bounded (`InstrLimit = 25`), so it is pragmatic rather than globally optimal.

Study notes:
- The key flow is `scavengeRegisterBackwards` -> `findSurvivorBackwards` -> optional `spill`.
- `spill` is worth reading carefully because it mixes generic slot reuse, target custom save/restore hooks, and emergency FI elimination.
- This file is about physical scratch-register recovery, not general register allocation.

## `sources/llvm-project/llvm/lib/CodeGen/RegisterUsageInfo.cpp`
Purpose: stores and prints per-function physical register clobber masks for LLVM’s interprocedural register allocation infrastructure.

Important symbols/configuration:
- `PhysicalRegisterUsageInfo` owns a `RegMasks` map from `Function*` to stored regmask vectors and an attached `TargetMachine`.
- Lifecycle: `setTargetMachine`, `doInitialization`, `doFinalization`, `storeUpdateRegUsageInfo`, `getRegUsageInfo`, `print`.
- Analysis/pass wrappers: `PhysicalRegisterUsageAnalysis`, `PhysicalRegisterUsageInfoPrinterPass`, and legacy `PhysicalRegisterUsageInfoWrapperLegacy`.
- External option `PrintRegUsage` controls final printing.

Dependencies:
- Depends on IR-level `Module`/`Function` and target-side `TargetMachine` / `TargetSubtargetInfo` / `TargetRegisterInfo`.
- Uses `MachineOperand::clobbersPhysReg` to interpret stored regmask bits when printing.

Integration role:
- This is metadata storage, not transformation logic.
- Lets later passes or tooling query which physical registers a function clobbers, enabling interprocedural RA decisions and diagnostics.

Risks:
- `print` assumes `TM` has been set and that stored regmasks are target-compatible.
- Storage is purely by `Function*`; invalidation is module-analysis-based and intentionally simple/stateless.

Study notes:
- Small file; the interesting part is architectural: it bridges machine-level regmask summaries into a reusable module analysis.
- The printed output is function-name ordered and enumerates all clobbered physical registers via TRI names, which is useful when tracing IPA register-allocation behavior.
