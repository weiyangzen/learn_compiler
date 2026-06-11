## `sources/llvm-project/llvm/lib/CodeGen/RegAllocGreedy.h`
- Purpose: declaration surface for LLVM’s greedy optimized-build register allocator, exposing the pass object `RAGreedy` plus its internal state/callback interfaces.
- Important symbols: `RAGreedy`, `ExtraRegInfo` (tracks `LiveRangeStage` and anti-eviction `Cascade` numbers), `GlobalSplitCandidate`/`BundleCand` for region splitting, `RAGreedyStats` for loop/block spill-copy reporting, and many `try*` helpers for assign/evict/split/recolor decisions.
- Dependencies: heavily coupled to `LiveIntervals`, `LiveRegMatrix`, `VirtRegMap`, `SplitKit`, `Spiller`, `SpillPlacement`, `RegisterClassInfo`, and the advisor interfaces `RegAllocEvictionAdvisor` / `RegAllocPriorityAdvisor`.
- Integration role: this is the hub API for greedy RA; it exposes enough state for advisor plugins while also acting as a `LiveRangeEdit::Delegate`, so interval edits, queueing, splitting, eviction, and recoloring all flow through one allocator object.
- Risks and study notes: most behavior is stateful and cross-cutting (`Queue`, `ExtraInfo`, split caches, broken hints, cutoff flags), so correctness depends on strict lifecycle/reset discipline in `run`/`releaseMemory`; useful reading order is `selectOrSplit*`, `tryLastChanceRecoloring`, then the `LiveRangeEdit` delegate callbacks.

## `sources/llvm-project/llvm/lib/CodeGen/RegAllocPBQP.cpp`
- Purpose: full implementation of the alternative PBQP-based register allocator, which repeatedly builds a PBQP graph, solves it, spills selected vregs, and reruns until allocation stabilizes.
- Important symbols/config: allocator registration via `RegisterPBQPRepAlloc("pbqp", ...)`; tuning flags `pbqp-coalescing` and debug-only `pbqp-dump-graphs`; pass class `RegAllocPBQP`; constraint classes `SpillCosts`, `Interference`, `Coalescing`; `PBQPVirtRegAuxInfo` changes spill-weight normalization.
- Dependencies: `LiveIntervals`, `VirtRegMap`, `Spiller`, `MachineBlockFrequencyInfo`, `MachineLoopInfo`, `MachineDominatorTree`, PBQP graph/solver APIs, and target hooks through `TargetSubtargetInfo::getCustomPBQPConstraints()`.
- Integration role: registered as a selectable regalloc backend; it converts LLVM liveness/register-class facts into PBQP node costs and interference/coalescing matrices, then maps solutions back into `VirtRegMap`.
- Risks: iterative spilling can cascade worklist growth; empty intervals are special-cased and assigned late; `initializeGraph` may pre-spill vregs with no legal physregs; the `FIXME` notes that the spiller still uses `DefaultVRAI` instead of PBQP-specific weighting; interference caching relies on allowed-register-set identity and local edge caches.
- Study notes: focus on `initializeGraph` for legal-register filtering, `Interference::apply` for sweep-line edge construction, and `mapPBQPToRegAlloc` for the spill/retry loop boundary.

## `sources/llvm-project/llvm/lib/CodeGen/RegAllocPriorityAdvisor.cpp`
- Purpose: provider-selection glue for register-allocation priority advisors, covering default, dummy, development, and release modes across legacy and new pass managers.
- Important symbols/config: hidden CLI option `regalloc-enable-priority-advisor`; provider classes `DefaultPriorityAdvisorProvider` and `DummyPriorityAdvisorProvider`; legacy analyses `DefaultPriorityAdvisorAnalysisLegacy` / `DummyPriorityAdvisorAnalysis`; `RegAllocPriorityAdvisorAnalysis::initializeProvider`; `callDefaultCtor` specialization.
- Dependencies: `RegAllocPriorityAdvisor.h`, `RegAllocGreedy.h`, `SlotIndexesWrapperPass`, LLVM pass initialization, and optional `LLVM_HAVE_TFLITE` support for development-mode ML-backed advisors.
- Integration role: this file does not rank intervals itself; it decides which advisor implementation greedy RA receives and ensures required analysis wiring exists for both PMs.
- Risks: mode selection is process-global via `cl::opt`; unavailable requested modes silently degrade to default with an emitted context error; lazy provider initialization means behavior depends on build flags and first-use path.
- Study notes: the constructor of `RegAllocPriorityAdvisor` shows the exact greedy allocator state surfaced to advisors: `LiveIntervals`, `VirtRegMap`, `MachineRegisterInfo`, `TargetRegisterInfo`, `RegisterClassInfo`, and two policy booleans.

## `sources/llvm-project/llvm/lib/CodeGen/RegAllocScore.cpp`
- Purpose: implements a scalar “quality” metric for generated register-allocation code by frequency-weighting copies, loads, stores, load+store ops, and rematerializations.
- Important symbols/config: hidden weights `regalloc-copy-weight`, `regalloc-load-weight`, `regalloc-store-weight`, `regalloc-cheap-remat-weight`, `regalloc-expensive-remat-weight`; `RegAllocScore::operator+=`, equality ops, `getScore`, and the two `calculateRegAllocScore` overloads.
- Dependencies: `MachineFunction`, `MachineBasicBlock`, `MachineInstr`, `MachineBlockFrequencyInfo`, and target `InstrInfo::isReMaterializable`.
- Integration role: this is evaluation/support infrastructure rather than allocator logic; it converts post-regalloc machine code into a numeric objective, likely for ML training or policy comparison.
- Risks: the metric is intentionally coarse and instruction-class based, so it ignores latency, register pressure, and target-specific spill complexity beyond block frequency; classification order matters (`isCopy` and remat checks happen before load/store checks).
- Study notes: the overload taking functional callbacks is the easiest unit-test seam and exposes the intended abstraction boundaries clearly.

## `sources/llvm-project/llvm/lib/CodeGen/RegAllocScore.h`
- Purpose: lightweight API/data model for regalloc scoring.
- Important symbols: `RegAllocScore` counter fields and event updaters (`onCopy`, `onLoad`, etc.), comparison operators, `getScore`, and the two `calculateRegAllocScore` declarations.
- Dependencies: only forward declarations plus `function_ref`, keeping the header small and test-friendly.
- Integration role: shared contract for any pass or test that wants to compute or compare allocator-quality scores without depending on score implementation details.
- Risks: score contents are mutable counters with no normalization or provenance tracking, so comparisons are only meaningful for the same function/scoring weights; ABI test annotations (`LLVM_ABI_FOR_TEST`) indicate some methods are exercised externally.
- Study notes: the semantic rule is explicit here: lower score is better when comparing policies for the same function.

## `sources/llvm-project/llvm/lib/CodeGen/RegUsageInfoCollector.cpp`
- Purpose: producer side of interprocedural register allocation metadata; computes per-function physical-register usage masks after register allocation.
- Important symbols/config: statistic `NumCSROpt`; helper `isCallableFunction`; worker `RegUsageInfoCollector::run`; `computeCalleeSavedRegs`; legacy and new-PM pass wrappers around `PhysicalRegisterUsageInfo`.
- Dependencies: `MachineRegisterInfo`, `MachineOperand` regmask encoding, `TargetFrameLowering`, `TargetRegisterInfo`, and module-scoped `PhysicalRegisterUsageInfo`.
- Integration role: scans a fully formed `MachineFunction`, derives a regmask where clobbered/defined physical registers are cleared, and stores that mask for later callsite propagation.
- Risks: analysis is skipped for non-callable calling conventions and dead/no-caller functions, so coverage is intentionally incomplete; comments mention “fully saved superregs” but the visible helper only adds subregs beyond target-provided saves; alias handling uses register aliases rather than regunits in the main scan and is marked with a `FIXME`.
- Study notes: understand the mask convention first: bits start as all-ones, then clobbered regs and aliases are cleared; intra-call clobbered registers are also force-cleared before per-register scanning.

## `sources/llvm-project/llvm/lib/CodeGen/RegUsageInfoPropagate.cpp`
- Purpose: consumer side of IPRA metadata; rewrites call instruction regmask operands using callee-specific saved/clobbered information when available.
- Important symbols: `RegUsageInfoPropagation`, `setRegMask`, `findCalledFunction`, legacy/new-PM pass wrappers, and `RUIP_NAME`.
- Dependencies: `PhysicalRegisterUsageInfo`, `MachineInstr`/`MachineFrameInfo`, module symbol lookup, and regmask operand support in `MachineOperand`.
- Integration role: runs on callers, finds direct callee references, queries previously collected reg-usage masks, and substitutes them into call operands so current-function register allocation can exploit narrower clobber sets.
- Risks: only handles callsites that expose a single direct `Function` via global or symbol operand; indirect calls or unresolved symbols do nothing; propagation is gated on `Function::isDefinitionExact()`, so approximate or interposable callees are ignored.
- Study notes: the pass is intentionally conservative and preserves all analyses; the fast exit on `!hasCalls() && !hasTailCall()` keeps it cheap on leaf functions.

## `sources/llvm-project/llvm/lib/CodeGen/RegisterBank.cpp`
- Purpose: implementation of `RegisterBank` validation, equality, and debug printing for GlobalISel register-bank metadata.
- Important symbols: `verify`, `covers`, `operator==`, `dump`, and `print`.
- Dependencies: `RegisterBankInfo`, `TargetRegisterInfo`, debug support, and the bank’s internal `CoveredClasses` bitmap.
- Integration role: represents one target register bank and provides assertions/debug tooling to ensure bank coverage metadata is internally coherent.
- Risks: the subclass-verification loop appears suspicious: inside the `SubRCId` loop it fetches `TRI.getRegClass(RCId)` again instead of `SubRCId`, so the debug-only verification path may fail to actually inspect subclasses; `operator==` assumes singleton bank instances per compilation.
- Study notes: `covers` is a simple bitmap test, while `print(..., IsForDebug=true)` is the practical way to inspect bank/class coverage during GlobalISel debugging.

## `sources/llvm-project/llvm/lib/CodeGen/RegisterBankInfo.cpp`
- Purpose: central GlobalISel register-bank mapping engine, including bank lookup, default instruction mapping inference, cached mapping object creation, verification, and operand-repair helpers.
- Important symbols: `DefaultMappingID` / `InvalidMappingID`; `getRegBank`, `getRegBankFromConstraints`, `constrainGenericRegister`, `getInstrMappingImpl`, `getInstrPossibleMappings`; cache-backed mapping types `PartialMapping`, `ValueMapping`, `InstructionMapping`; repair helper `OperandsMapper`; debug statistics counting mapping creation/access.
- Dependencies: `MachineRegisterInfo`, `TargetRegisterInfo`, `TargetInstrInfo`, `RegisterBank`, `LLT`, `APInt`, `TargetOpcode`, and numerous LLVM ADT/hash utilities.
- Integration role: this is the shared abstraction layer between target bank descriptions and generic machine instructions; targets rely on it to infer or validate bank assignments and to materialize repaired virtual registers when remapping operands.
- Risks: mapping caches are keyed only by `hash_code` in the visible code, with no structural collision check, so correctness implicitly assumes collisions are negligible; default inference for copy-like instructions is heuristic and may reject underconstrained cases; `applyDefaultMapping` only handles single-breakdown operand mappings and repairs types after replacement.
- Study notes: read in this order: `getInstrMappingImpl` to see inference rules, then `PartialMapping`/`ValueMapping` verification invariants, then `OperandsMapper` to understand how new virtual registers are allocated and associated with original operands.

## `sources/llvm-project/llvm/lib/CodeGen/RegisterClassInfo.cpp`
- Purpose: computes dynamic per-function register-class allocation order and pressure-set limits, accounting for reserved registers, callee-saved aliases, target cost tables, and allocator direction.
- Important symbols/config: hidden stress knob `stress-regalloc`; `runOnMachineFunction`; `compute`; `computePSetLimit`; state such as `CalleeSavedAliases`, `IgnoreCSRForAllocOrder`, `RegCosts`, `Reserved`, `PSetLimits`, and `Tag`.
- Dependencies: `TargetRegisterInfo`, `TargetSubtargetInfo`, `MachineRegisterInfo`, register pressure set metadata, and target-provided register costs / `ignoreCSRForAllocationOrder` policy.
- Integration role: this is foundational allocator metadata used by greedy and related allocators to build allocation orders and pressure expectations that are valid for the current function’s calling convention and reserved-register set.
- Risks: behavior is intentionally approximate for pressure-set limits (`computePSetLimit` says so directly); cached state must be invalidated whenever target, reverse-order policy, CSR set, ignore-CSR hints, or reserved regs change; `stress-regalloc` can silently clip allocatable registers for testing.
- Study notes: the core policy in `compute` is “volatile/non-CSR regs first, CSR aliases later unless target says to ignore CSR placement,” with `LastCostChange` preserving where cost tiers shift inside the final order.
