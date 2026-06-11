## `sources/llvm-project/llvm/lib/CodeGen/TargetInstrInfo.cpp`
Implements the target-independent default behavior for `llvm::TargetInstrInfo`, the core machine-instruction hook surface used after instruction selection. This file covers instruction metadata queries, commutation/predication helpers, load/store folding, rematerialization checks, machine-combiner pattern generation, scheduling/hazard defaults, outlining legality, and debug/value-description helpers.

Important symbols and configuration:
- Hidden CLI knobs: `disable-sched-hazard`, `acc-reassoc`, `acc-min-depth`, `acc-max-width`. These directly gate pre-RA hazard recognition and accumulator-chain reassociation aggressiveness.
- Core default hooks: `getRegClass`, `insertNoop`, `getInlineAsmLength`, `ReplaceTailWithBranchTo`, `commuteInstruction{,Impl}`, `PredicateInstruction`, `reMaterialize`, `duplicate`, `lowerCopy`, `isReMaterializableImpl`, `isSchedulingBoundary`, `CreateTarget{,MI,PostRA}HazardRecognizer`.
- Memory folding path is central: `foldMemoryOperand` handles generic FI folding, special-cases `STACKMAP`/`PATCHPOINT`/`STATEPOINT` via `foldPatchpoint`, and inline asm via `foldInlineAsmMemOperand`. It also attaches `MachineMemOperand`s and clones symbol metadata.
- Machine combiner support lives here: reassociation detection (`isReassociationCandidate`, `hasReassociableSibling`), opcode inversion handling (`getReassociationOpcodes`), alternative-sequence synthesis (`reassociateOps`, `genAlternativeCodeSequence`), and accumulator-tree rewriting (`getAccumulatorChain`, `reduceAccumulatorTree`).

Dependencies and integration role:
- Deeply coupled to CodeGen IR types: `MachineInstr`, `MachineBasicBlock`, `MachineFunction`, `MachineRegisterInfo`, `MachineFrameInfo`, `MachineMemOperand`, `LiveIntervals`, `VirtRegMap`, `StackMaps`, schedulers/hazard recognizers, and target descriptors (`TRI`, `TargetLowering`, `TargetFrameLowering`).
- Serves as the default implementation layer that backends inherit from and selectively override. Many methods are intentionally conservative or `llvm_unreachable`, forcing targets to define behavior where semantics or encoding are target-specific.
- Interfaces with multiple late backend passes: pre/post-RA scheduling, machine combiner, remat, copy lowering, stackmap/statepoint lowering, function outlining, MIR printing, and debug-info value tracking.

Risks and sharp edges:
- Many helpers assume common operand layouts (`def, src1, src2`) and explicit-register operands; unusual instructions must override or they silently become non-optimizable.
- Folding/reassociation manipulates kills, tied operands, subregs, implicit defs, and flags; correctness depends on subtle invariants. Comments already note a known weakness: accumulator rewriting can lose subregister information.
- `getInlineAsmLength` is intentionally approximate and only recognizes a restricted `.space` form; targets with variable-length instructions should override.
- Default hazard recognizers are permissive/basic. Targets relying on precise pipeline hazards must supply custom recognizers.
- Rematerialization logic is conservative but still depends on accurate `mayLoad`, invariance, physreg const-ness, and side-effect modeling.

Study notes:
- Read this as the semantic contract for target backends: every place that says “target should implement/override” marks a backend responsibility boundary.
- The most backend-sensitive areas are memory folding, copy lowering, reassociation legality/opcode inversion, and scheduling hazard hooks.
- For compiler-flow understanding, trace how `foldMemoryOperand`, `lowerCopy`, `genAlternativeCodeSequence`, and `getOutliningType` are consumed by later CodeGen passes.

## `sources/llvm-project/llvm/lib/CodeGen/TargetLoweringBase.cpp`
Implements the shared, target-independent base of `llvm::TargetLowering`. This file establishes legalization defaults, runtime-libcall mappings, register/type property computation, jump-table and memory-access heuristics, stack protector/safestack hooks, reciprocal-estimate parsing, and several SelectionDAG/GlobalISel support utilities.

Important symbols and configuration:
- Hidden CLI knobs: `jump-is-expensive`, `min-jump-table-entries`, `max-jump-table-size`, `jump-table-density`, `optsize-jump-table-density`, `min-bit-test-cmps`, `max-store-memset`, `max-store-memcpy`, `max-store-memmove`, `disable-strictnode-mutation`.
- Large `RTLIB` mapping layer converts EVTs/MVTs and atomic op properties into concrete runtime libcalls: shifts/div/rem, FP conversions, transcendentals, vector libcalls, outlined atomics, sync builtins, unordered-atomic memset/memcpy/memmove.
- Constructor and `initActions()` establish global legalization defaults: many ISD ops default to `Expand`, select operations default to `LibCall` or `Promote`, illegal tiny integers (`i2`, `i4`) are pre-marked for expansion, strict FP mutation is controlled here.
- Type/register legalization core: `getTypeConversion`, `computeRegisterProperties`, `getVectorTypeBreakdown{,MVT}`, `findRepresentativeClass`, `getShiftAmountTy`, `getSetCCResultType`.
- Lowering/runtime helpers: `emitPatchPoint`, `GetReturnInfo`, stack guard/safestack accessors, memory-access checks, switch/jump-table heuristics, reciprocal estimate parsing, MMO flag builders, and `shouldLocalize` for GlobalISel rematerialization/localization.

Dependencies and integration role:
- Sits at the boundary between IR/SelectionDAG/GlobalISel and target-specific lowering. It depends on `ISD` opcodes, `EVT`/`MVT`/`LLT`, `Machine*` classes, `RuntimeLibcallInfo`, `TargetMachine`, `TargetRegisterInfo`, `DataLayout`, IR attributes/types, atomics, and profile/size heuristics.
- Provides the baseline policy every backend starts from before adding target-specific legality, calling convention, addressing-mode, and libcall overrides.
- Feeds multiple subsystems: DAG legalization, SelectionDAGBuilder, TTI switch lowering heuristics, stackmaps/statepoints, stack protector insertion, safe stack lowering, memory-op formation, and GlobalISel placement heuristics.

Risks and sharp edges:
- This file encodes many global defaults; missing target overrides may produce correct but poor code, or accidentally route expensive operations through libcalls/expansions.
- Type legalization paths are intricate, especially for vectors, scalable vectors, soft-float modes, and promoted half/bfloat16. Small changes can cascade through register counts and calling convention lowering.
- `emitPatchPoint` and libcall/stackmap handling rely on operand conventions and MMO construction details; mistakes here affect GC/statepoint correctness and binary interfaces.
- Reciprocal estimate parsing is string-based and fatal on malformed refinement syntax.
- Addressing mode legality and misaligned access checks are deliberately conservative defaults, so target performance heavily depends on overriding them appropriately.

Study notes:
- `initActions()` and `computeRegisterProperties()` are the best entry points for understanding default legalization policy and how targets refine it.
- The `RTLIB` helpers are effectively ABI/runtime contracts: they map IR-level unsupported ops to compiler-rt/libgcc entry points and outlined atomic helpers.
- For backend work, pay special attention to the interaction between type legalization (`getTypeConversion`), register decomposition (`getVectorTypeBreakdown`), and memory legality (`allowsMemoryAccess*`), because those shape nearly every downstream lowering decision.
