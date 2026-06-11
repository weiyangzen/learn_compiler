## `sources/llvm-project/llvm/lib/CodeGen/ModuloSchedule.cpp`
Purpose: implements software-pipelined loop expansion for `ModuloSchedule`, with three expansion strategies: the classic `ModuloScheduleExpander`, the kernel-rewrite/peeling-based `PeelingModuloScheduleExpander`, and an MVE-oriented unrolled expander `ModuloScheduleExpanderMVE`. It also contains a test pass and annotator for schedule metadata.

Important symbols/configuration: `SwapBranchTargetsMVE` alters conditional-branch target ordering for the MVE path; helpers `getPhiRegs`, `getInitPhiReg`, `getLoopPhiReg` decode loop PHIs; `ModuloScheduleExpander::expand/generatePipelinedLoop/generateProlog/generateEpilog/generateExistingPhis/generatePhis` do the core CFG cloning and SSA repair; `KernelRewriter` rewrites a kernel block in-place to match schedule stage ordering; `EliminateDeadPhis` and `KernelOperandInfo` support the peeling implementation and self-validation; `ModuloScheduleTest` parses post-instr symbols like `Stage-%d_Cycle-%d`, builds a `ModuloSchedule`, expands it, then cleans up.

Dependencies: heavily coupled to `MachineFunction`, `MachineBasicBlock`, `MachineInstr`, `MachineRegisterInfo`, `LiveIntervals`, target hooks in `TargetInstrInfo`, loop analysis via `analyzeLoopForPipelining`, and memory-offset queries (`getMemOperandWithOffset`, `getIncrementValue`, `getBaseAndOffsetPosition`). The code mutates CFG, PHIs, virtual registers, and live interval maps together.

Integration role: this is the backend lowering step that turns an abstract modulo schedule into executable machine CFG with prolog/kernel/epilog blocks, repaired loop exits, branch conditions, register renaming, and memory-offset adjustment. The peeling expander appears to be a newer correctness-oriented alternative, with `validateAgainstModuloScheduleExpander()` comparing its kernel against the classic expander.

Risks: very stateful code with many stage-number conventions, `VRMap`/`VRMapPhi` index arithmetic, PHI special cases, and direct `LiveIntervals` maintenance; several paths rely on target analyzability and assertions; memory operand updating is conservative when delta cannot be computed and explicitly does not support scalable offsets; MVE `canApply()` intentionally rejects many loop/phi shapes.

Study notes: follow control flow in this order: schedule metadata -> kernel rewrite/cloning -> PHI generation/renaming -> branch fixups -> dead cleanup. The peeling path is structurally easier to reason about than the classic path because it first builds a “correct” kernel then peels/filters stages. The test pass at the bottom is the clearest entry point for understanding expected schedule annotations and expansion lifecycle.

## `sources/llvm-project/llvm/lib/CodeGen/MultiHazardRecognizer.cpp`
Purpose: provides `MultiHazardRecognizer`, a thin wrapper that aggregates multiple `ScheduleHazardRecognizer` instances and presents them as one recognizer.

Important symbols/configuration: `AddHazardRecognizer` updates `MaxLookAhead`; `atIssueLimit`, `ShouldPreferAnother` use `llvm::any_of`; `getHazardType` returns the first non-`NoHazard` result; `PreEmitNoops` returns the maximum noop requirement across recognizers via `std::accumulate`.

Dependencies: only depends on the hazard-recognizer interface plus STL/ADT helpers. No CFG or register-state logic lives here.

Integration role: lets a target or pass compose independent hazard models without writing a bespoke merged recognizer. It forwards lifecycle/state calls (`Reset`, `EmitInstruction`, `AdvanceCycle`, `RecedeCycle`, `EmitNoop`) to all children.

Risks: semantics are intentionally simple but not neutral. `getHazardType` is first-hit wins, while noop counts are max-reduced; if recognizers have conflicting policies or hidden coupling, composition may not be associative or obviously correct.

Study notes: the file is small; the main thing to verify elsewhere is how recognizer ordering is chosen, since that affects which non-`NoHazard` result is observed first.

## `sources/llvm-project/llvm/lib/CodeGen/NonRelocatableStringpool.cpp`
Purpose: implements a non-relocatable DWARF string pool that assigns stable indices and byte offsets to strings without using relocation-backed symbols.

Important symbols/configuration: `getEntry` interns/updates an entry, assigning `Index`, `Offset`, `Symbol=nullptr`, and bumping `CurrentEndOffset` by `S.size() + 1`; `internString` inserts a non-indexed placeholder entry; `getEntriesForEmission` filters indexed entries and sorts them by `Index`.

Dependencies: uses the `DwarfStringPoolEntry`/`DwarfStringPoolEntryRef` types from the corresponding header and LLVM ADT containers/sort.

Integration role: supports debug-info emission where string data is laid out directly and consumers need deterministic offsets/order for emission.

Risks: offset/index assignment only happens when `getEntry` is called; `internString` alone does not make an entry emit-ready. Re-lookup of a non-indexed entry upgrades it, so caller ordering affects final index order.

Study notes: the indexing contract is simple: first indexed use determines both stable order and physical offset. `getEntriesForEmission` is the authoritative emission list.

## `sources/llvm-project/llvm/lib/CodeGen/OptimizePHIs.cpp`
Purpose: machine-function pass that removes degenerate PHI structures after legalization, specifically single-value PHI cycles and dead PHI-only cycles.

Important symbols/configuration: `OptimizePHIs::IsSingleValuePHICycle` recursively walks PHIs and copy chains, tracking a unique non-PHI source in `SingleValReg`; `IsDeadPHICycle` checks whether all uses stay inside a PHI cycle; `OptimizeBB` applies both transforms; statistics `NumPHICycles` and `NumDeadPHICycles` count wins.

Dependencies: relies on `MachineRegisterInfo` for defs/uses, `TargetInstrInfo` for pass setup only, and pass registration for both legacy and new PM.

Integration role: reduces useless SSA structure before later backend passes, improving register-pressure and simplifying PHI elimination.

Risks: recursion is capped at 16 PHIs, so larger/crazier cycles are intentionally ignored; copy-skipping only handles plain virtual-to-virtual copies with no subregs; after replacement it must clear kill flags on the surviving register because liveness changes.

Study notes: this is a targeted cleanup, not general PHI simplification. The interesting behavior is in how it tolerates cycles/chains while refusing ambiguous multiple-source cases.

## `sources/llvm-project/llvm/lib/CodeGen/PHIElimination.cpp`
Purpose: lowers machine PHI nodes out of SSA form by inserting copies or `IMPLICIT_DEF`s on predecessor edges, while preserving/update live analyses and optionally splitting critical edges to improve coalescing.

Important symbols/configuration: command-line flags `disable-phi-elim-edge-splitting`, `phi-elim-split-all-critical-edges`, and `no-phi-elim-live-out-early-exit` alter splitting policy; `PHIEliminationImpl::run` orchestrates edge splitting, `leaveSSA()`, PHI-use analysis, lowering, and cleanup; `LowerPHINode` is the core transformer; `VRegPHIUseCount`, `ImpDefs`, and `LoweredPHIs` track edge-local usage counts, deferred dead implicit defs, and reusable lowered PHIs.

Dependencies: tightly integrated with `MachineRegisterInfo`, `LiveVariables`, `LiveIntervals`, `MachineLoopInfo`, dominator/postdominator trees, branch probability/frequency info, and helper `findPHICopyInsertPoint` from `PHIEliminationUtils`. It also uses target hooks `createPHIDestinationCopy`, `createPHISourceCopy`, and `isUnspillableTerminator`.

Integration role: this is the canonical SSA-destruction pass before some register allocators. It also opportunistically splits critical edges when doing so can reduce copy interference or keep copies out of loops.

Risks: correctness depends on synchronizing multiple analyses during mutation. `LowerPHINode` has many special cases: all-undef PHIs, reused incoming registers for identical PHIs, unspillable terminators, kill/dead flag transfer, and direct live-interval surgery. The pass explicitly distinguishes `LiveVariables` and `LiveIntervals` semantics for PHI uses on edges.

Study notes: the best reading path is `run()` -> `SplitPHIEdges()` -> `analyzePHINodes()` -> `LowerPHINode()`. The reusable-PHI optimization (`LoweredPHIs`) only activates when all predecessors are critical, to avoid hashing cost and because identical lowered PHIs otherwise do not usefully recur.

## `sources/llvm-project/llvm/lib/CodeGen/PHIEliminationUtils.cpp`
Purpose: helper logic for choosing a safe insertion point for PHI source copies in predecessor blocks.

Important symbols/configuration: `hasInlineAsmBrToSuccessor` detects `INLINEASM_BR` cases that require special handling; `findPHICopyInsertPoint` places copies after local defs of `SrcReg` but before calls to EH pads or `INLINEASM_BR`, then normalizes past PHIs/labels and before debug nodes.

Dependencies: uses `MachineBasicBlock`, `MachineInstr`, `MachineRegisterInfo`, and `TargetOpcode`.

Integration role: used by PHI elimination to avoid inserting copies after control-transfer points that may bypass the intended successor edge.

Risks: comments explicitly assume at most one call-with-EHPad-successor or `INLINEASM_BR` per block. Placement is edge-sensitive and must respect both defs and exceptional/indirect control flow.

Study notes: this file encodes the backend’s practical notion of “edge execution point” for copies. It is small but important for exceptional CFG correctness.

## `sources/llvm-project/llvm/lib/CodeGen/PHIEliminationUtils.h`
Purpose: header declaration for `findPHICopyInsertPoint`.

Important symbols/configuration: exposes one utility function taking predecessor block, successor block, and source register, returning a `MachineBasicBlock::iterator`.

Dependencies: only includes `MachineBasicBlock.h`.

Integration role: shared declaration for PHI elimination helpers.

Risks: formatting is slightly non-idiomatic, but functionally it is just a thin declaration surface.

Study notes: behavior is entirely in the `.cpp`; this header just marks the helper as part of the local CodeGen utility boundary.

## `sources/llvm-project/llvm/lib/CodeGen/PatchableFunction.cpp`
Purpose: inserts machine-level patchable prologue markers for functions with `patchable-function-entry` or `patchable-function` attributes.

Important symbols/configuration: `PatchableFunction::run` checks function attributes and inserts either `TargetOpcode::PATCHABLE_FUNCTION_ENTER` or `TargetOpcode::PATCHABLE_OP` with immediate `2`; for `"patchable-function"` it asserts the only supported string value is `"prologue-short-redirect"` and forces function alignment to 16.

Dependencies: uses `MachineFunction`, `MachineBasicBlock`, `BuildMI`, target instruction info, and pass registration. Legacy pass requires `NoVRegs`.

Integration role: backend support for runtime patching/probing schemes by reserving predictable prologue instruction bytes/alignment in final machine code.

Risks: behavior is attribute-driven and intentionally narrow; the debug assertion shows only one patching mode is implemented here. It mutates the first MBB unconditionally when attributes are present.

Study notes: the file is simple; the main external dependency is target lowering/MC support for the patchable opcodes inserted here.

## `sources/llvm-project/llvm/lib/CodeGen/PeepholeOptimizer.cpp`
Purpose: implements a broad machine-level peephole optimization pass spanning extension reuse, compare elimination, select simplification, load folding, immediate folding, copy/bitcast rewriting, redundant copy removal, recurrence commuting around loop-header PHIs, and cleanup of non-allocatable physical-register copies.

Important symbols/configuration: command-line knobs include `aggressive-ext-opt`, `disable-peephole`, `disable-adv-copy-opt`, `disable-non-allocatable-phys-copy-opt`, `rewrite-phi-limit`, and `recurrence-chain-limit`; the `Rewriter` hierarchy (`CopyRewriter`, `InsertSubregRewriter`, `ExtractSubregRewriter`, `RegSequenceRewriter`, `UncoalescableRewriter`) abstracts copy-like rewrites; `ValueTracker` and `ValueTrackerResult` trace copy-related provenance through copies, bitcasts, subreg ops, and PHIs; `optimizeExtInstr`, `optimizeCmpInstr`, `optimizeCoalescableCopy`, `optimizeUncoalescableCopy`, `foldLoadInto`, `foldImmediate`, `foldRedundantCopy`, `foldRedundantNAPhysCopy`, and `optimizeRecurrence` are the main transforms.

Dependencies: depends on `TargetInstrInfo` and `TargetRegisterInfo` for almost every optimization hook, plus `MachineRegisterInfo`, optional dominator tree for aggressive extension reuse, and loop info for recurrence handling. It also uses `MachineFunction::Delegate` callbacks to keep internal copy-tracking state coherent across instruction mutation.

Integration role: late SSA-stage machine cleanup and profitability pass, intended to simplify/register-bank-friendlify code before later allocation/scheduling stages.

Risks: this file mixes many independent transforms with local invariants. Several optimizations are intentionally conservative: no physical-reg source chasing in `findNextSource`, bounded PHI recursion, no SUBREG_TO_REG rewrites in unsafe cases, and many early exits when subreg composition or regclass constraints are uncertain. Since it mutates instructions in-place while iterating, correctness depends on `LocalMIs`, delegate callbacks, and careful kill-flag clearing.

Study notes: read `run()` first to see actual pass ordering, because transforms enable each other. `ValueTracker` is the core abstraction for the copy-rewrite family; recurrence optimization is a separate loop-header niche aimed at improving future PHI-copy coalescing.

## `sources/llvm-project/llvm/lib/CodeGen/PostRAHazardRecognizer.cpp`
Purpose: pass that runs a target post-RA hazard recognizer in simple top-down program order and inserts noops where required, without invoking a scheduler.

Important symbols/configuration: `PostRAHazardRecognizer::run` gets a target recognizer from `CreateTargetPostRAHazardRecognizer`, queries `PreEmitNoops` before each instruction, inserts them via `TII->insertNoops`, then calls `EmitInstruction` and advances cycle at issue limit; statistic `NumNoops` counts inserted noops.

Dependencies: uses `ScheduleHazardRecognizer`, `TargetInstrInfo`, `MachineLoopInfo`, and pass plumbing for both legacy and new PMs.

Integration role: provides hazard handling for targets that need recognizer behavior even without normal post-RA scheduling, and explicitly handles hazards at the start of basic blocks/regions by never resetting the recognizer between blocks.

Risks: global top-down traversal is deliberate and differs from scheduler region behavior; targets that assume resets between regions would need to ensure their recognizer semantics tolerate this. The pass does nothing if the target returns no recognizer.

Study notes: the key design point is in the file comment and implementation match: no recognizer reset across blocks, so block-entry hazards are modeled continuously rather than per-region.
