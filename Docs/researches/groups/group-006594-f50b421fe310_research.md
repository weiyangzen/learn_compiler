## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZInstrVector.td`
Purpose: TableGen source for a large slice of SystemZ vector ISA lowering. It defines instruction records, aliases, operand typing, feature gating, and SelectionDAG patterns for vector moves, immediates, loads/stores, permutes, integer/fp arithmetic, comparisons, string ops, NNP assist ops, packed-decimal ops, and special `i128`/`f128` support.

Important symbols/configuration:
- Heavy use of feature predicates: `FeatureVector`, `FeatureVectorEnhancements1/2/3`, `FeatureVectorPackedDecimal*`, `FeatureNNPAssist`. These gate emission by subtarget capability.
- Record families like `UnaryVRRa`, `BinaryVRRc`, `TernaryVRRe`, `StoreVRX`, etc. are the backend’s instruction schema layer; this file instantiates them for concrete mnemonics/opcodes.
- Pattern glue is extensive: `Pat`, `multiclass`, and helper classes such as `VectorExtractSubreg`, `ReplicatePeephole`, `GenericVectorOps`, `BlendVectorOps`, `BitwiseVectorOps`, `FullVectorShiftOps`, saturating truncate helpers, etc.
- Important pseudo-lowering hooks include DAG operators/intrinsics such as `z_vector_extract`, `z_vector_insert`, `z_replicate`, `z_vicmph*`, `int_s390_*`, and pseudo instructions like `SCmp128Hi`, `UCmp128Hi`, `Select128`.

Dependencies/integration role:
- Depends on the SystemZ TableGen framework defined elsewhere: register classes like `VR128`, scalar regs `GR32/GR64/FP*`, operand classes like `bdxaddr12only`, and generic instruction templates.
- Integrates SelectionDAG IR operations and SystemZ-specific intrinsics to concrete encodings and asm aliases.
- Important bridge for ABI/tooling: handles how `i128`, `f128`, scalar FP-in-vector, byte-swaps, and packed decimal map onto actual vector registers and opcodes.

Risks:
- Pattern priority is delicate. Several comments explicitly tweak `AddedComplexity` to bias one match over another; changing surrounding patterns can silently regress instruction selection.
- Feature-gated overlap is high; adding new patterns without careful predicate scoping can emit unavailable instructions on older CPUs.
- `i128` support mixes general vector ops, extract/insert logic, and pseudo compare/select operations; easy place for legalization regressions.
- Side-effect flags on divide/remainder-like ops matter for correctness and scheduling.

Study notes:
- Read by thematic blocks: moves/immediates/load-store, permutes, widening/narrowing, integer ops, comparisons, FP ops, string/decimal/NNP assists.
- The multiclasses near the middle and end explain the backend’s abstraction style better than the individual defs.
- The `i128` and scalar-FP-in-vector sections are especially useful for understanding non-obvious register-lane conventions.

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZLDCleanup.cpp`
Purpose: MachineFunction pass that deduplicates local-dynamic TLS base fetches so repeated `TLS_LDCALL` sequences in a function reuse one computed module TLS base per dominator path.

Important symbols/configuration:
- `SystemZLDCleanup : MachineFunctionPass`.
- Requires `MachineDominatorTreeWrapperPass` and preserves CFG.
- Uses `SystemZMachineFunctionInfo::getNumLocalDynamicTLSAccesses()` as a cheap early-exit filter.
- Core methods:
  - `VisitNode`: dominator-tree preorder walk, carrying current cached TLS base virtual register.
  - `SetRegister`: after first `TLS_LDCALL`, copies `R2D` into a new virtual `GR64BitRegClass` register.
  - `ReplaceTLSCall`: replaces later `TLS_LDCALL` with `COPY` back into `R2D`.

Dependencies/integration role:
- Assumes `TLS_LDCALL` returns the TLS base in physical register `R2D`.
- Relies on Machine IR dominance rather than dataflow analysis, which is enough for path-local reuse.
- Coupled to `SystemZMachineFunctionInfo` bookkeeping done earlier in lowering/isel.

Risks:
- Correctness depends on no intervening semantic change to what `R2D` means for `TLS_LDCALL`.
- Only preorder dominance propagation is modeled; if future TLS sequences require more context than “last dominating base value,” this pass becomes insufficient.
- The pass rewrites instructions in-place while iterating; current code is careful, but changes to iterator behavior would be sensitive.

Study notes:
- This is a targeted MIR cleanup, not a generic CSE pass.
- The design is minimal: first dominating call materializes a vreg snapshot; later calls become copies into the ABI-required physical result register.

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZLongBranch.cpp`
Purpose: Late MachineFunction pass that ensures SystemZ branch instructions stay within architectural displacement limits by converting out-of-range branches to longer forms.

Important symbols/configuration:
- `SystemZLongBranch : MachineFunctionPass` with `getRequiredProperties().setNoVRegs()`: intended after register allocation.
- Range constants: `MaxBackwardRange = 0x10000`, `MaxForwardRange = 0xfffe`.
- State structs:
  - `MBBInfo`: block address, non-terminator size, alignment, terminator count.
  - `TerminatorInfo`: branch MI, assumed address/size, target block, extra relaxed size.
  - `BlockPosition`: running assumed address plus conservative alignment knowledge.
- Two-phase conservative algorithm:
  - `initMBBInfo`: addresses assuming no branch relaxation.
  - Early exit if all branches fit.
  - `setWorstCaseAddresses`: addresses assuming all relaxable branches use long form.
  - `relaxBranches`: single walk deciding branch-by-branch using final backward and worst-case forward addresses.
- Relaxation helpers:
  - Simple opcode swaps: `J -> JG`, `BRC -> BRCL`.
  - Structural splits: `BRCT/BRCTG` become decrement+`BRCL`; compare-and-branch families become compare+`BRCL`.

Dependencies/integration role:
- Uses `SystemZInstrInfo::getBranchInfo` and instruction sizing.
- Mutates MIR after layout is known enough to reason about byte ranges.
- Updates debug values for branch-on-count replacements via `substituteDebugValuesForInst`.

Risks:
- Address arithmetic is conservative by design; may over-relax relative to a fixed-point relaxation algorithm, trading code size for compile-time predictability.
- `MBBInfo::Size` and `NumTerminators` are never reset inside `initMBBInfo`; correctness relies on `MBBs.resize` value-initialization on fresh vectors each run.
- Assumes terminators are clustered at block end except debug instructions.
- Any new relaxable branch opcode must be added to both `describeTerminator` and `relaxBranch`.

Study notes:
- The key idea is “worst-case forward / exact-so-far backward” address reasoning to avoid quadratic relaxation.
- Good file to study for LLVM target-specific late layout repair passes.

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZMCInstLower.cpp`
Purpose: Lowers `MachineInstr`/`MachineOperand` into MC-layer `MCInst`/`MCOperand` objects for asm emission and object generation.

Important symbols/configuration:
- `getSpecifierForTFlags`: maps SystemZ target flags masked by `SystemZII::MO_SYMBOL_MODIFIER` to MC asm specifiers `S_None`, `S_GOT`, `S_INDNTPOFF`.
- `getExpr`: converts symbolic machine operands (`MBB`, global, external symbol, jump table, constant pool, block address) into `MCSymbolRefExpr`, adding constant offsets where applicable.
- `lowerOperand`: registers and immediates become direct `MCOperand`s; everything else goes through symbolic expression lowering.
- `lower`: copies opcode and all non-implicit operands into `MCInst`.

Dependencies/integration role:
- Sits between `SystemZAsmPrinter` and the MC layer.
- Depends on `SystemZMCAsmInfo` specifier enum and `SystemZAsmPrinter` symbol accessors.
- Essential for relocation semantics: GOT/TLS-like modifiers are represented here, not in generic asm printing.

Risks:
- `getSpecifierForTFlags` recognizes only the visible subset of modifiers; adding a new symbol modifier without extending this switch will hard-fail.
- Offsets are suppressed for `MBB` and jump table operands; this is intentional and target-format-sensitive.
- Implicit operands are dropped wholesale in `lower`, so any backend feature that requires them at MC level must encode them explicitly.

Study notes:
- Small but central file: most target asm/object bugs around symbol references or reloc variants eventually touch this logic.
- Compare with operand definitions in `SystemZOperands.td` to understand how symbolic operands reach this stage.

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZMCInstLower.h`
Purpose: Declaration of the SystemZ MC lowering helper used by the asm printer.

Important symbols/configuration:
- Class `SystemZMCInstLower` stores `MCContext &Ctx` and `SystemZAsmPrinter &AsmPrinter`.
- Public API:
  - `lower(const MachineInstr*, MCInst&)`
  - `lowerOperand(const MachineOperand&)`
  - `getExpr(const MachineOperand&, SystemZ::Specifier)`

Dependencies/integration role:
- Includes `SystemZMCAsmInfo.h` for `SystemZ::Specifier`.
- Forward-declares MC/Machine/AsmPrinter types to keep compile dependencies light.
- Shared utility layer for final emission; header is intentionally narrow.

Risks:
- Interface assumes all symbolic lowering cases can be expressed via `SystemZ::Specifier`; if relocation complexity grows, this API may need expansion.
- `lowerOperand` returns by value while `getExpr` returns arena-owned `MCExpr*`; lifetime depends on `MCContext`.

Study notes:
- Read together with the `.cpp`; the header mainly shows the intended layering boundary.

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZMachineFunctionInfo.cpp`
Purpose: Out-of-line definitions for `SystemZMachineFunctionInfo`, mainly to anchor the vtable and support cloning into a new `MachineFunction`.

Important symbols/configuration:
- `anchor()` pins the vtable to this TU.
- `clone(...)` delegates to `DestMF.cloneInfo<SystemZMachineFunctionInfo>(*this)`.

Dependencies/integration role:
- Works with LLVM’s `MachineFunctionInfo` cloning infrastructure, used by MIR duplication/transforms.

Risks:
- Minimal implementation, but cloning is shallow-by-member-copy through `cloneInfo`; future pointer-owning fields in `SystemZMachineFunctionInfo` would need extra care.

Study notes:
- The interesting semantics are in the header; this file is mostly linkage/plumbing.

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZMachineFunctionInfo.h`
Purpose: Per-function target-specific state for SystemZ codegen, covering ABI frame details, varargs bookkeeping, TLS local-dynamic access counting, and z/OS XPLINK-specific metadata.

Important symbols/configuration:
- `SystemZ::GPRRegs`: compact description of a saved/restored GPR range plus stack offset.
- `SystemZMachineFunctionInfo` fields:
  - `SizeOfFnParams`: caller parameter area size.
  - `SpillGPRRegs` / `RestoreGPRRegs`: callee-save GPR ranges.
  - `VarArgsFirstGPR` / `VarArgsFirstFPR`, `VarArgsFrameIndex`, `RegSaveFrameIndex`.
  - `FramePointerSaveIndex`.
  - `NumLocalDynamics`: count of local-dynamic TLS accesses.
  - `VRegADA`: incoming z/OS XPLINK ADA virtual register.
- Exposes simple getters/setters plus `incNumLocalDynamicTLSAccesses()` and `clone()`.

Dependencies/integration role:
- Used across frame lowering, varargs lowering, TLS cleanup, and z/OS ABI support.
- `NumLocalDynamics` directly feeds `SystemZLDCleanup` early-exit logic.

Risks:
- This is a shared mutable state bag; pass ordering matters because consumers assume producers already initialized relevant fields.
- `unsigned`/`int` mix for frame indices is historical but easy to misuse.
- The TLS access counter is monotonic only; if earlier transformations remove accesses without updating it, cleanup just becomes less precise, not incorrect.

Study notes:
- Good map of backend concerns not naturally expressible in generic LLVM `MachineFunction`.
- The comments are ABI-centric and indicate which later passes likely read each field.

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZMachineScheduler.cpp`
Purpose: SystemZ-specific machine scheduler strategies for both pre-RA and post-RA scheduling.

Important symbols/configuration:
- Pre-RA: `SystemZPreRASchedStrategy : GenericScheduler`
  - `initializeLatencyReduction()` detects long def-use chains and toggles latency scheduling heuristics based on region shape.
  - `definesCmp0Src()` tracks compare-with-zero source register lifetime to help compare elimination.
  - `tryCandidate()` customizes bottom-up candidate choice with physreg bias, latency reduction, weak-edge preference, compare-zero preservation, then original order.
  - `initPolicy()` forces `OnlyBottomUp = true` and conditionally enables pressure tracking only for self-loop regions with enough instructions.
  - `schedNode()` maintains `Cmp0SrcReg` state based on scheduled instructions and CC clobbers.
- Post-RA: `SystemZPostRASchedStrategy : MachineSchedStrategy`
  - Maintains per-MBB `SystemZHazardRecognizer` state in `SchedStates`.
  - `enterMBB()` optionally seeds hazard state from a single predecessor or loop latch/header relationship.
  - `advanceTo()` feeds already-fixed instructions into the recognizer.
  - `pickNode()` chooses from `Available` using grouping cost, resource cost, height, then original order.
  - `releaseTopNode()` marks high-priority SUs that affect decoder grouping or use unbuffered resources.

Dependencies/integration role:
- Pre-RA relies on generic scheduler infra plus `SystemZInstrInfo` compare-zero queries.
- Post-RA is tightly coupled to `SystemZHazardRecognizer`, `TargetSchedModel`, and `MachineLoopInfo`.
- Cross-basic-block hazard-state transfer is notable: it tries to model decoder/resource state beyond one scheduled region.

Risks:
- Heuristics are intentionally architecture-tuned and somewhat opaque; small changes can shift code quality non-locally.
- Pre-RA compare-zero tracking assumes specific CC-def/use patterns; adding new compare-like ops requires updating `SystemZInstrInfo` helpers, not this file alone.
- Post-RA state inheritance from a single predecessor is optimistic; correctness is preserved because it is only heuristic state, but profitability may vary with CFG shape.
- Manual `new`/`delete` management of hazard recognizers is simple but easy to regress if ownership changes.

Study notes:
- Read with the header and hazard recognizer implementation to understand the cost model.
- Pre-RA logic is about dependency shaping; post-RA logic is about decode/resource scheduling and block-to-block continuity.

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZMachineScheduler.h`
Purpose: Declarations for the SystemZ pre-RA and post-RA scheduling strategies.

Important symbols/configuration:
- `SystemZPreRASchedStrategy`
  - State: `Cmp0SrcReg`, `HasDataSequences`.
  - Overrides: `tryCandidate`, `initPolicy`, `initialize`, `schedNode`.
- `SystemZPostRASchedStrategy`
  - Holds `MachineLoopInfo`, `SystemZInstrInfo`, a `TargetSchedModel`, current `MBB`, current `HazardRec`, and persistent `SchedStates`.
  - Nested `Candidate` stores `GroupingCost` and `ResourcesCost`.
  - Nested `SUSorter` orders `Available` first by `isScheduleHigh`, then height, then original order.
  - `SUSet` wraps `std::set<SUnit*>`.
  - Overrides region/mode hooks such as `shouldTrackPressure=false`, `doMBBSchedRegionsTopDown=true`, `enterMBB`, `leaveMBB`, `pickNode`, `schedNode`, `releaseTopNode`.

Dependencies/integration role:
- Includes `SystemZHazardRecognizer.h` and generic machine scheduler headers.
- Encodes the contract between generic LLVM scheduling infrastructure and SystemZ-specific heuristics.

Risks:
- `std::map`/`std::set`-based structures are fine for small scheduling regions but are heuristic infrastructure, not obviously cheap under extreme code size.
- Comments indicate design assumptions, e.g. top-down post-RA scheduling only; extending to bottom-up would require more than local edits.

Study notes:
- The header clearly separates policy intent: pre-RA focuses on latency/coalescing/compare elimination, post-RA on grouping/resources/hazard state continuity.

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZOperands.td`
Purpose: TableGen source defining SystemZ operand classes, immediate forms, PC-relative operands, memory addressing modes, and many SelectionDAG complex patterns used by instruction definitions.

Important symbols/configuration:
- Generic operand-building abstractions:
  - `ImmediateAsmOperand`, `ImmediateTLSAsmOperand`, `ImmediateOp`, `ImmOpWithPattern`, `Immediate`.
  - `PCRelAsmOperand`, `PCRelOperand`, `PCRelTLSOperand`, `PCRelAddress`.
  - `AddressAsmOperand`, `AddressOperand`, `AddressingMode`, and specialized `BDMode`, `BDXMode`, `BDLMode`, `BDRMode`, `BDVMode`, `LXAMode`.
- Immediate extraction transforms such as `LL16`, `LH16`, `HL16`, `HH16`, `LF32`, `HF32`, `SIMM8`, `UIMM8`, `SIMM16`, `UIMM32`, etc. These normalize operands into target constants without accidental sign-extension.
- Concrete immediate families:
  - `imm32*`, `imm64*`, `simm32`, `uimm32`, `imm64zx48`, etc.
  - Floating-point immediates `fpimm0`, `fpimmneg0`.
- Symbolic/branch operands:
  - `brtarget16`, `brtarget32`, BPP variants, TLS call variants `brtarget16tls`/`brtarget32tls`, `pcrel32`.
- Addressing modes:
  - Many named selectors such as `bdaddr12only`, `bdaddr20pair`, `bdxaddr12only`, `laaddr20pair`, `bdladdr12onlylen4`, `bdvaddr12only`, etc.
- Misc:
  - `cond4` models a 4-bit condition-code mask immediate.

Dependencies/integration role:
- This is foundational TableGen infrastructure consumed by instruction `.td` files like `SystemZInstrVector.td`.
- Hooks into assembler/parser/printer methods by name (`parse*`, `add*Operands`, `print*Operand`, `decode*Operand`, `getImmOpValue<...>`), so backend C++ and TableGen must stay synchronized.
- ComplexPattern selectors (`selectPCRelAddress`, `selectBDAddr...`, etc.) are implemented elsewhere in the backend.

Risks:
- Many operand definitions are stringly-coupled to C++ parser/encoder/decoder methods; renames easily break generation.
- Immediate predicates intentionally distinguish signed vs unsigned forms because the assembler is strict; using the wrong family can cause assembly failures even if the bit pattern fits.
- Address mode families encode subtle selection preferences (`Pair` vs `Only`, special suffixes like `Only128`), which directly affect instruction choice and temporary-register pressure.

Study notes:
- This file is the operand vocabulary for the target. Understanding it makes the instruction definition files much easier to read.
- The comments around addressing-mode naming conventions are especially useful for decoding later `.td` records.
