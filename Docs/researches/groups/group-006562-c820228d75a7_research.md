## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVCallingConv.cpp`
- Purpose: implements RISC-V argument/return lowering for standard CC, `Fast`, and `GHC`, including ABI- and extension-specific register/stack assignment.
- Important symbols: `CC_RISCV`, `RetCC_RISCV`, internal `CC_RISCV_Impl`, `CC_RISCV_FastCC`, `CC_RISCV_GHC`, `CC_RISCVAssign2XLen`, `allocateRVVReg`, and the many static register lists for GPR/FPR/RVV argument banks.
- Dependencies: `CCState`, `CCValAssign`, `RISCVSubtarget`, `RISCVMachineFunctionInfo`, `RISCVTargetLowering`, `DataLayout`, and target ABI/extension queries such as `hasStdExtZfinx`, `hasStdExtZdinx`, `hasVInstructions`, `isPExtPackedType`.
- Integration role: central backend ABI policy point used by lowering; it decides when values stay in scalar/FP/vector regs, spill to stack, get bitcast/custom-reg treatment, or are passed indirectly. The comments explicitly push some aggregate coercion decisions to frontends.
- Risks: behavior is highly feature-conditional and ABI-sensitive; several paths are marked interim/TODO (`RVV` CC, ILP32E vararg/alignment compatibility). Return-value restrictions (`ValNo > 1`, packed double cases) are easy ABI regression points. Nested-function static-chain handling hard-fails for CF-protection with E ABIs.
- Study notes: track the decision order in `CC_RISCV_Impl` carefully: special `nest`, return restrictions, hard-float ABI use, `Z*inx` integer-FP paths, vararg alignment fixup, split/pending logic, then vector/indirect fallback. The `FastCC` and `GHC` implementations are separate policies, not tweaks of the standard path.

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVCallingConv.h`
- Purpose: public declaration surface for the custom RISC-V calling-convention hooks and exported helper `RISCV::getArgGPRs`.
- Important symbols: `CC_RISCV`, `RetCC_RISCV`, `RISCV::getArgGPRs`.
- Dependencies: `RISCVBaseInfo.h` for ABI enum/register types and `CallingConvLower.h` for `CCAssignFn`.
- Integration role: included by lowering code that needs the target-specific CC functions or ABI-selected argument GPR list.
- Risks: interface is intentionally small; any mismatch between declarations here and specialized behavior in the `.cpp` will surface late in lowering.
- Study notes: this file only exposes the generic entry points; most policy is intentionally private to the implementation file.

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVCallingConv.td`
- Purpose: TableGen source for callee-saved register sets used across ABI variants, interrupt handlers, vector-enabled variants, and RVE reductions.
- Important symbols: `CSR_ILP32E_LP64E`, `CSR_ILP32_LP64`, FP variants, vector-augmented variants, `CSR_Interrupt*`, `CSR_RT_MostRegs`, `CSR_NoRegs`, `CSR_IPRA`.
- Dependencies: TableGen `CalleeSavedRegs`, register naming sequences, and RISC-V register classes/names generated elsewhere.
- Integration role: feeds generated register-mask/preservation data used by register info and prologue/epilogue logic; the comment notes `CSR_NoRegs` is needed by `RISCVRegisterInfo::getNoPreservedMask()`.
- Risks: this file is ABI-critical despite its simplicity; wrong inclusion/subtraction of vector or FP regs changes save/restore contracts. Interrupt/RVE variants are especially easy to get subtly wrong.
- Study notes: despite the filename, this file is about preserved-register sets, not full argument-lowering rules; those live in `RISCVCallingConv.cpp`.

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVCodeGenPrepare.cpp`
- Purpose: target-specific IR cleanup/preparation before SelectionDAG, mainly to avoid poor RVV lowering patterns and expose better scalar/immediate forms.
- Important symbols: `RISCVCodeGenPrepare`, legacy/new pass wrappers, and transforms in `visitAnd`, `widenVPMerge`, `visitIntrinsicInst`, `expandMulReduction`, `expandVPStrideLoad`.
- Dependencies: `InstVisitor`, `PatternMatch`, `IRBuilder`, `DominatorTree`, `ValueTracking`, `RISCVSubtarget`, vector/reduction intrinsics.
- Integration role: runs before instruction selection to reshape IR into forms the RISC-V backend lowers better, especially around RVV mask merges, reductions, and zero-stride vector loads.
- Risks: transforms are profitability- and legality-sensitive. `widenVPMerge` mutates loop-carried PHI cycles; `expandMulReduction` assumes power-of-two decomposition and exact/known VLEN cases; `expandVPStrideLoad` requires known-nonzero VL.
- Study notes: this pass is strongly RVV-focused. The most interesting patterns are “widen i1 mask work to i8 to simplify lowering” and “turn scalar loop-carried reduction state into vector-carried state to avoid scalar/vector crossings.”

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVCombine.td`
- Purpose: defines GlobalISel combiner pipelines and a custom post-legalization rule for folding FP-zero stores to integer zero stores.
- Important symbols: `RISCVPreLegalizerCombiner`, `RISCVO0PreLegalizerCombiner`, `fold_fp_zero_store`, `RISCVPostLegalizerCombiner`.
- Dependencies: GlobalISel combine infrastructure from `llvm/Target/GlobalISel/Combine.td`, plus backend C++ helpers `matchFoldFPZeroStore` and `applyFoldFPZeroStore`.
- Integration role: declarative hook point that wires backend-specific combines into the GlobalISel pipeline at pre- and post-legalization stages.
- Risks: the `.td` only declares the rule shape; correctness depends on the C++ matcher/applier staying aligned with register bank/legalization assumptions.
- Study notes: most combines listed in `RISCVPostLegalizerCombiner` are shared/common recipes; `fold_fp_zero_store` is the visible RISC-V-specific addition here.

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVConstantPoolValue.cpp`
- Purpose: implements the RISC-V-specific `MachineConstantPoolValue` subtype for global-value and external-symbol constant-pool entries.
- Important symbols: constructors, `Create` factories, `getExistingMachineCPValue`, `addSelectionDAGCSEId`, `print`, `equals`.
- Dependencies: `MachineConstantPool`, `FoldingSetNodeID`, LLVM IR `Type`/`GlobalValue`, and string handling.
- Integration role: gives the backend a deduplicatable, printable, CSE-identifiable constant-pool object for target-specific pool entries.
- Risks: uniqueness/equality is only on `GV` pointer or symbol string; any future need for relocation mode / target flags / offset would require extending identity logic.
- Study notes: `getExistingMachineCPValue` performs a linear scan and checks alignment compatibility first, then `equals`. The ext-symbol constructor hardcodes `i64` type.

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVConstantPoolValue.h`
- Purpose: declaration of the RISC-V constant-pool value class used by the backend.
- Important symbols: `RISCVConstantPoolValue`, `RISCVCPKind`, `Create`, `isGlobalValue`, `isExtSymbol`, `getExistingMachineCPValue`, `addSelectionDAGCSEId`, `print`, `equals`.
- Dependencies: `MachineConstantPoolValue`, `StringRef`, casting/error utilities, forward declarations for `GlobalValue` and `LLVMContext`.
- Integration role: public type boundary for target code that needs to create or inspect RISC-V constant-pool entries.
- Risks: the representation is a tagged union by convention (`GV` plus `StringRef S` with `Kind`), so misuse depends on callers respecting `Kind`.
- Study notes: there is no explicit ownership of external symbol storage beyond `StringRef`; caller/lifetime assumptions matter.

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVDeadRegisterDefinitions.cpp`
- Purpose: late machine pass that rewrites dead virtual register defs on side-effecting/load-store instructions to architectural zero registers, reducing useless result writes.
- Important symbols: `RISCVDeadRegisterDefinitions`, `runOnMachineFunction`, `NumDeadDefsReplaced`.
- Dependencies: `LiveIntervals`, `SlotIndexes`, live-debug/live-stack preservation, `TargetInstrInfo`, RISC-V zero-register aliases (`X0`, `X0_W`, `X0_H`, `X0_Pair`).
- Integration role: micro-optimization after instruction selection/RA analysis, leveraging dead-def flags and liveness to convert unused destinations into x0-like sinks.
- Risks: pass deliberately skips many computational instructions because some nop-like encodings are reserved as HINTs. Correctness depends on tied-operand checks, early-clobber avoidance, and register-class containment tests.
- Study notes: only dead virtual defs are rewritten, and their live intervals are explicitly removed. Visible quirk: `LiveIntervalsWrapperPass` is listed twice in analysis usage, which looks redundant.

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVExpandAtomicPseudoInsts.cpp`
- Purpose: expands atomic pseudo instructions into explicit LR/SC control-flow loops as late as possible to preserve forward-progress constraints.
- Important symbols: `RISCVExpandAtomicPseudo`, `expandAtomicBinOp`, `expandAtomicMinMaxOp`, `expandAtomicCmpXchg`, helper opcode selectors `getLRForRMW*`/`getSCForRMW*`, and masked-merge helpers.
- Dependencies: `RISCVInstrInfo`, `RISCVSubtarget`, `MachineBasicBlock` surgery, `MachineInstrBuilder`, `LivePhysRegs`, atomic orderings/binops.
- Integration role: lowers pseudo atomics into concrete machine CFG patterns with ordering-aware LR/SC opcodes, optional masked update sequences, and successor/live-in maintenance.
- Risks: very CFG-sensitive; the pass creates/splits blocks, splices remaining instructions, and recomputes live-ins. Ordering selection depends on `Ztso`. Masked ops are only supported for 32-bit paths. The debug-only size assert relies on pseudo `Size` metadata being exact.
- Study notes: `tryToFoldBNEOnCmpXchgResult` is a useful local peephole that absorbs a following compare-result branch into the generated cmpxchg loop head. Min/max has a special fast path using `MIN/MAX` inside permissive LR/SC loops when `Zbb` is available.

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVExpandPseudoInsts.cpp`
- Purpose: expands non-atomic RISC-V pseudos, both post-RA and pre-RA, into concrete instruction sequences.
- Important symbols: post-RA `RISCVExpandPseudo`, pre-RA `RISCVPreRAExpandPseudo`, and helpers for conditional ops, `VMSET/VMCLR`, `Zfinx/Zdinx` moves/loads/stores, `PseudoReadVLENBViaVSETVLIX0`, and address/TLS materialization.
- Dependencies: `RISCVInstrInfo`, `RISCVSubtarget`, `MachineInstrBuilder`, `LivePhysRegs`, `MCContext`, register-info subregister queries, relocation target flags like `MO_PCREL_HI`, `MO_TLS_*`, `MO_TLSDESC_*`.
- Integration role: this is a major lowering bridge from backend pseudos to real instructions. Pre-RA expansion mainly handles address materialization and TLS sequences; post-RA expansion handles conditional execution emulation and extension-specific pseudo cleanup.
- Risks: many paths mutate operands or build multi-instruction sequences that must preserve memoperands, kill flags, and live-ins. Conditional-op lowering can either branch-split CFG or map to Qualcomm conditional-move instructions if available. RV32 Zdinx load/store expansion temporarily mutates offsets for global/CPI operands and must restore them correctly.
- Study notes: good anchors are `expandCCOpToCMov` for vendor-specific predicated lowering, `expandAuipcInstPair` for generic PC-relative materialization, and the RV32 Zdinx helpers for pair-register/subregister handling.

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVFeatures.td`
- Purpose: canonical TableGen registry of RISC-V ISA extensions, vendor extensions, predicates, bitmasks, tuning features, and CPU-family selectors.
- Important symbols: base classes `RISCVExtension`, `RISCVExperimentalExtension`, `RISCVExtensionBitmask`, `RISCVTuneFeature`; then hundreds of `FeatureStdExt*`, `FeatureVendor*`, `Has*`, `No*`, and tuning flags like `FeaturePermissiveZalrsc`, `FeatureForcedAtomics`, `TuneShortForwardBranchIALU`.
- Dependencies: TableGen `SubtargetFeature`, `Predicate`, `AssemblerPredicate`, implication lists, and generated `RISCVSubtarget` fields.
- Integration role: this file is the feature model for the backend. It drives `-mattr` names, implication graphs, assembler predicates, subtarget booleans, feature-bit encoding, and many legalization/selection condition checks seen elsewhere in this subset.
- Risks: manual implication/bitmask maintenance is error-prone, especially with experimental naming, shorthand extensions, and predicates that encode nontrivial semantic groupings. Some comments note implications enforced outside TableGen (`RISCVISAInfo`) because they cannot be expressed here.
- Study notes: read the top-level helper classes first. Then separate mental buckets: standard ISA/extensions, vendor extensions, LLVM-specific codegen/tuning features, and CPU-family tags. Many backend conditionals in other files map directly to `Has*` predicates defined here.

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVFoldMemOffset.cpp`
- Purpose: machine pass that tries to eliminate `ADDI` address-adjustment chains by folding the offset through simple arithmetic into later load/store immediates.
- Important symbols: `RISCVFoldMemOffset`, `foldOffset`, helper wrapper `FoldableOffset`.
- Dependencies: `MachineRegisterInfo`, machine opcode knowledge for `ADD`, `SH*ADD`, `ADD_UW` family, `SLLI`, and scalar/FP load/store opcodes with immediate offsets.
- Integration role: post-isel address simplifier that propagates one known offset through a small arithmetic graph and rewrites all foldable memory users if every use is acceptable.
- Risks: the analysis is intentionally conservative and bails on unsupported users or non-virtual regs. It refuses simple direct ADDI+mem cases because other optimizations should cover them. Visible bug in this snippet: `MadeChange` is never set to `true` after successful folding, so the pass may mutate MIR while reporting no change.
- Study notes: `foldOffset` is a forward dataflow over register uses, tracking each derived register’s contribution from the original `ADDI` immediate. It only succeeds if every encountered use stays within the supported arithmetic/load-store subset and final folded offsets remain 12-bit signed immediates.
