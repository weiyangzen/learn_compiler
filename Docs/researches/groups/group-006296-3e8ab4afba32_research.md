## `sources/llvm-project/llvm/lib/CodeGen/MachineVerifier.cpp`
Purpose: implements LLVM’s machine-level verifier pass for `MachineFunction`, checking MIR structural correctness, CFG consistency, operand/form constraints, register typing/class/bank invariants, liveness data (`LiveVariables`, `LiveIntervals`, `LiveStacks`, `SlotIndexes`), stack frame metadata, stack protector placement, PHIs, bundles, debug metadata, and many GlobalISel generic opcode rules.

Important symbols/configuration:
`MachineVerifier` is the core worker with constructors for legacy pass, new pass manager, and direct verification entrypoints. `ReportedErrors` serializes error reporting across threads via `ReportedErrorsLock` and can fatal on first error. `BBInfo` caches per-block reachability, live-in/out/killed/passed/required vreg sets, and predecessor/successor sets. Public integration points are `MachineVerifierPass::run`, `MachineVerifierLegacyPass`, `createMachineVerifierPass`, and `MachineFunction::verify(...)` overloads. Verification behavior depends heavily on `MachineFunctionProperties` such as `hasNoVRegs`, `hasFailedISel`, `hasSelected`, `hasRegBankSelected`, `hasTracksDebugUserValues`, `hasNoPHIs`, and `hasTiedOpsRewritten`. The hidden enabling note in the header comment is `-verify-machineinstrs`.

Dependencies:
Consumes target hooks and metadata from `TargetInstrInfo`, `TargetRegisterInfo`, `RegisterBankInfo`, `TargetLowering`, `MachineFrameInfo`, `MCAsmInfo`, and IR personality/inline-asm/intrinsic metadata. Uses optional analyses from legacy PM or MFAM cache: `LiveIntervals`, `LiveVariables`, `LiveStacks`, `SlotIndexes`. Also invokes `MachineConvergenceVerifier` and locally computes a `MachineDominatorTree` when convergence tokens exist.

Integration role:
This is a late/throughout-pipeline integrity gate for MIR producers and transforms. It validates both generic pre-isel MIR and selected target MIR, with extensive opcode-specific checks in `verifyPreISelGenericInstruction` and selected-MIR checks in `visitMachineInstrBefore`/`visitMachineOperand`. The verifier cross-checks target-declared operand constraints against actual operands and cross-validates analysis products against instruction semantics, making it the main debugging backstop for backend pass bugs.

Risks:
The file is large and rule-dense, so behavior is easy to regress when new opcodes, operand forms, or properties are introduced. Generic opcode verification is highly manual; missing a new `TargetOpcode` case can silently weaken checks. Some rules intentionally tolerate transient invalid states (`hasFailedISel`, generic vregs before selection, bundle/header exceptions), so misuse of function properties can mask bugs. Liveness checks are subtle around PHIs, early-clobber, subranges, regunits, bundled instructions, and EH pads.

Study notes:
Follow the lifecycle: `verify()` initializes context, pulls optional analyses, walks MBBs/instructions/operands, then runs whole-function postpasses in `visitMachineFunctionAfter()`. Key reading anchors are `visitMachineBasicBlockBefore`, `visitMachineInstrBefore`, `visitMachineOperand`, `checkLiveness*`, `calcRegsPassed`, `calcRegsRequired`, `checkPHIOps`, `verifyLiveInterval`, `verifyStackFrame`, and `verifyStackProtector`. The file doubles as executable documentation for MIR invariants, especially for GlobalISel typing/banking rules and live interval semantics.

## `sources/llvm-project/llvm/lib/CodeGen/MacroFusion.cpp`
Purpose: implements a machine-scheduler DAG mutation that clusters two instructions so the scheduler keeps them adjacent for target macro-fusion opportunities.

Important symbols/configuration:
`EnableMacroFusion` is the hidden `cl::opt<bool>` gate (`-misched-fusion`, default true). `NumFused` and `NumFusionConflicts` are statistics. Helpers `isHazard`, `getPredClusterSU`, `hasLessThanNumFused`, and `fuseInstructionPair` encode clustering policy. `MacroFusion` stores a list of target-provided `MacroFusionPredTy` predicates and a `FuseBlock` mode; `createMacroFusionDAGMutation` constructs the mutation and disables full-block scanning when `BranchOnly` is requested.

Dependencies:
Built on scheduler data structures `ScheduleDAGInstrs`, `SUnit`, `SDep`, and `ScheduleDAGMutation`, plus target callbacks through `TargetInstrInfo` and `TargetSubtargetInfo`. Debug/statistics infrastructure comes from LLVM support libraries.

Integration role:
This is a post-processing scheduler mutation, not an instruction selector or legality pass. `apply()` scans either the whole scheduling region or just the `ExitSU`, asking target predicates whether an anchor instruction can fuse and whether one of its predecessors forms a valid pair. On success, `fuseInstructionPair` adds a `Cluster` edge, assigns cluster indices, zeros latency on the pair edge, and adds artificial edges to keep unrelated dependencies from being scheduled between the fused instructions.

Risks:
The implementation currently supports only pairs; the `assert(hasLessThanNumFused(..., 2))` and TODOs document that longer chains need more dependency surgery. Fusion can be blocked by pre-existing clustering (`isClustered`), producing conflicts rather than partial merges. Because it rewrites scheduling constraints with artificial edges and latency tweaks, incorrect target predicates can overconstrain scheduling or create poor schedules even if correctness remains intact.

Study notes:
Read `scheduleAdjacentImpl()` first for selection logic, then `fuseInstructionPair()` for graph rewrites. The important invariant is that only strong/data predecessor edges are considered, while weak, anti, and output hazards are skipped. The mutation is target-policy-driven: this file provides generic scheduling mechanics, while targets decide which `(FirstMI, SecondMI)` pairs are worth fusing.
