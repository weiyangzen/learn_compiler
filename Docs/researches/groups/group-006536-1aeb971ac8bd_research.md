## `sources/llvm-project/llvm/lib/Target/Mips/MipsInstrFPU.td`
Purpose: TableGen definition file for MIPS floating-point ISA support. It defines SelectionDAG nodes, operand types, predicates for FP register modes, reusable instruction templates, concrete FP instructions, pseudo-instructions, aliases, and isel patterns for scalar/pair-single FPU operations.

Important symbols/configuration:
- Custom DAG node types and nodes: `SDT_MipsFPCmp`, `MipsFPCmp`, `MipsFPBrcond`, `MipsTruncIntFP`, `MipsBuildPairF64`, `MipsExtractElementF64`, `MipsMTC1_D64`.
- FP mode predicates: `IsFP64bit`, `NotFP64bit`, `IsSingleFloat`, `IsNotSoftFloat`, `HasMips3D`; register-mode classes `FGR_32`, `FGR_64`, `HARDFLOAT`.
- Core instruction templates: `ADDS_FT`, `ABSS_FT`, `ROUND_M`, `MFC1_FT`, `MTC1_FT`, `LW_FT`, `SW_FT`, `MADDS_FT`, `BC1F_FT`, `CEQS_FT`, `C_COND_FT`.
- Concrete instruction families cover conversions, arithmetic, compare/branch, loads/stores, moves to/from GPRs and control regs, fused multiply-add/subtract, pair-single ops, and assembler pseudos/aliases.

Dependencies/integration:
- Built on generic MIPS base classes from `MipsInstrInfo.td`/`MipsInstrFormats.td` such as `InstSE`, `MMRel`, `StdMMR6Rel`, encoding classes like `ABSS_FM`, `ADDS_FM`, `BC1F_FM`, `MFC1_FM`, `LW_FM`.
- Consumes subtarget predicates and register operands defined elsewhere (`FGR32Opnd`, `AFGR64Opnd`, `FGR64Opnd`, `FCCRegsOpnd`, `Feature*`).
- Feeds generated opcodes and metadata used later by C++ hazard logic in `MipsInstrInfo.cpp` (`HasFPUDelaySlot` explicitly names `MTC1`, `MFC1`, `DMTC1`, `DMFC1`, `FCMP_*`).

Risks:
- Heavy predicate layering means feature interactions are easy to mis-specify, especially `FGR_32` vs `FGR_64`, `NotInMicroMips`, R5900 exclusions, and MIPS32r6/64r6 removals.
- Several comments mark architectural workarounds or known gaps: `MTC1_64_FT` “white lie” tied to `expandBuildPairF64`, `FCMP_*` hardwires `fcc = 0`, and `LUXC1` notes a FIXME for `FGR_32`.
- Many aliases collapse to `$fcc0`; correctness depends on assembler/parser rejection paths for unsupported ISA forms.

Study notes:
- The file is organized from DAG semantics to templates to concrete instructions to aliases/patterns; reading in that order helps.
- `AdditionalPredicates`, `DecoderNamespace`, `Uses = [FCR31]`, and `mayRaiseFPException` are the main behavioral knobs.
- The pattern section at the end is key for understanding how IR ops like `fpextend`, `fpround`, integer↔FP conversion, and fused-negate forms map onto MIPS FPU instructions.

## `sources/llvm-project/llvm/lib/Target/Mips/MipsInstrFormats.td`
Purpose: Encodes the reusable binary layout classes for standard MIPS instructions and establishes per-instruction format tags used by the emitter/decoder path.

Important symbols/configuration:
- Format tags: `Pseudo`, `FrmR`, `FrmI`, `FrmJ`, `FrmFR`, `FrmFI`, `FrmOther`.
- Mapping helpers for standard-to-microMIPS relationships: `MMRel`, `StdMMR6Rel`, `Std2MicroMips`, `Std2MicroMipsR6`.
- Base instruction classes: `MipsInst`, `InstSE`, `MipsPseudo`, `PseudoSE`, `MipsAsmPseudoInst`.
- Encoding classes model raw bitfields for major instruction families: integer (`ADD_FM`, `ADDI_FM`, `BEQ_FM`, `EXT_FM`, `CACHEOP_FM`), system/COP (`MFC3OP_FM`, `COP0_TLB_FM`, `HYPCALL_FM`), and FP (`ADDS_FM`, `ABSS_FM`, `MFC1_FM`, `MADDS_FM`, `BC1F_FM`, `CEQS_FM`, `CMov_*`).

Dependencies/integration:
- `MipsInst` inherits `Instruction` and `PredicateControl`; later `.td` files attach semantic patterns and ISA predicates to these encodings.
- `TSFlags` packing here must stay synchronized with `MCTargetDesc/MipsBaseInfo.h`; flags exposed are `FormBits`, `isCTI`, `hasForbiddenSlot`, `hasFCCRegOperand`.
- All higher-level instruction definition files, including `MipsInstrFPU.td` and `MipsInstrInfo.td`, instantiate these format classes.

Risks:
- Bitfield classes are low-level and repetitive; a wrong field position silently produces mis-encodings.
- The `InstrMapping` tables rely on `BaseOpcode`/`Arch` conventions being set consistently in instruction definitions.
- `TSFlags` synchronization is a hard ABI-like contract between TableGen output and C++ consumers.

Study notes:
- `MipsInst` is the real hub: it fixes size, namespace, opcode top bits, operand lists, asm string, pattern list, and target-specific flags.
- Distinguish semantic superclass (`InstSE`) from encoding classes (`*_FM`); later files combine both in each `def`.
- The FP encoding classes near the end are directly reused by most definitions in `MipsInstrFPU.td`.

## `sources/llvm-project/llvm/lib/Target/Mips/MipsInstrInfo.cpp`
Purpose: C++ implementation of `TargetInstrInfo` behavior for MIPS after TableGen-generated opcodes/descriptors exist. It handles nop creation, branch analysis/insertion/removal, hazard reasoning, compact-branch rewriting, instruction verification, and some debug/value-tracking helpers.

Important symbols/configuration:
- Construction/dispatch: `MipsInstrInfo::create`, ctor stores `Subtarget` and `UncondBrOpc`.
- NOP helpers: `getNop`, `insertNoop`, `insertNop`; `insertNop` chooses `SLL`, `SLL_MM`, or `SLL_MMR6` based on subtarget mode.
- Branch pipeline: `AnalyzeCondBr`, `analyzeBranch` overloads, `BuildCondBr`, `insertBranch`, `removeBranch`, `reverseBranchCondition`.
- Compact branch logic: `isBranchOffsetInRange`, `getEquivalentCompactForm`, `genInstrWithNewOpc`.
- Hazard/delay-slot helpers: `SafeAfterMflo`, `SafeInForbiddenSlot`, `SafeInFPUDelaySlot`, `SafeInLoadDelaySlot`, `HasForbiddenSlot`, `HasFPUDelaySlot`, `HasLoadDelaySlot`.
- Verification/value tracking: `verifyInstruction`, `describeLoadedValue`, `isAddImmediate`, plus serializable target-flag support.

Dependencies/integration:
- Depends on generated opcodes/descriptors from `MipsGenInstrInfo.inc` and TSFlags defined by TableGen in `MipsInstrFormats.td`.
- Hazard logic hardcodes opcodes generated from `.td` files, especially FP opcodes from `MipsInstrFPU.td`.
- Subtarget feature queries drive mode-specific behavior: MIPS16 exclusion, microMIPS, MIPS32r6 compact branches, indirect-jump hazards.

Risks:
- Many correctness decisions are opcode-enumeration-based rather than property-driven; adding new delay-slot-sensitive or compact branch opcodes requires manual updates.
- `getEquivalentCompactForm` has subtle architectural constraints, e.g. MIPSr6 forbids both operands being zero on some compact branches.
- `verifyInstruction` only checks selected instructions (`ext/ins`, some indirect jumps); other malformed operand combinations depend on earlier validation layers.
- `genInstrWithNewOpc` rewrites operands for zero-register compact forms and special JI*C/JIALC forms; this is an easy place for operand-order or implicit-op bugs.

Study notes:
- Read alongside `MipsInstrInfo.h` first, then follow branch analysis, then compact-form rewriting, then hazard logic.
- The file shows which TableGen properties are consumed in practice: `isUnconditionalBranch`, `isCommutable`, `TSFlags`, opcode IDs, implicit ops, memrefs.
- `describeLoadedValue`/`isAddImmediate` are smaller but useful for LLVM’s debug/value tracking and deserve attention if investigating param value reconstruction.

## `sources/llvm-project/llvm/lib/Target/Mips/MipsInstrInfo.h`
Purpose: Declares the MIPS-specific `TargetInstrInfo` interface and the abstract hooks subclasses must fill for ISA variants such as MIPS16 and standard encoding.

Important symbols/configuration:
- Core class: `MipsInstrInfo : public MipsGenInstrInfo`.
- State: `Subtarget`, `UncondBrOpc`.
- Branch classification enum: `BranchType` with `BT_None`, `BT_NoBranch`, `BT_Uncond`, `BT_Cond`, `BT_CondUncond`, `BT_Indirect`.
- Public API includes branch analysis/editing, hazard queries, compact-branch selection, size calculation, stack load/store wrappers, opcode morphing (`genInstrWithNewOpc`), verification, target-flag serialization, and loaded-value description.
- Abstract hooks: `getOppositeBranchOpc`, `storeRegToStack`, `loadRegFromStack`, `adjustStackPtr`, `getAnalyzableBrOpc`.
- Namespace `Mips::FClassMask` defines floating-point classification bitmasks.

Dependencies/integration:
- Pulls in generated instruction declarations via `MipsGenInstrInfo.inc`.
- The abstract methods are implemented by concrete subtarget-specific instruction info classes created through `createMips16InstrInfo` and `createMipsSEInstrInfo`.
- C++ implementation in `MipsInstrInfo.cpp` matches these declarations closely.

Risks:
- API surface mixes generic TII concerns with MIPS-specific hazard and compact-branch handling; changes need coordination with both subclass implementations and TableGen opcode/property definitions.
- `BT_Indirect` comment has a typo (“indirct”), harmless but signals older code.
- Wrapper overloads for stack slot access ignore `VReg`/`SubReg` and delegate to offset-based virtuals; subclass semantics need to preserve expectations.

Study notes:
- This header is the best map of what behavior lives in C++ versus TableGen.
- The two key seams are branch handling and stack/register movement; most other target behavior is inherited or generated.
- `FClassMask` is the only visible FP ABI-ish constant set here; actual FP instruction semantics live in `MipsInstrFPU.td`.

## `sources/llvm-project/llvm/lib/Target/Mips/MipsInstrInfo.td`
Purpose: Main MIPS instruction-definition hub. It declares custom SelectionDAG nodes, predicates, operand/parser classes, reusable instruction templates, concrete integer/system/branch instructions, pseudo-instructions, aliases, generic isel patterns, and then includes the specialized FPU/MIPS64/MIPS16/MSA/microMIPS subfiles.

Important symbols/configuration:
- Custom DAG nodes for calls, tail calls, hi/lo relocations, sync, bitfield ops, load-left/right, multiply/divide/accumulator ops, EH return.
- Broad predicate set mirrors `MipsSubtarget` features: ISA levels, ABI width, microMIPS/MIPS16 mode, ASE presence, PIC mode, hazard mode, endianness, R5900, virtualization, GINV, op fusion.
- ISA/adjective helper classes: `GPR_32`, `GPR_64`, `ISA_MIPS1`, `ISA_MIPS32R2_NOT_32R6_64R6`, `ASE_*`, `ABI_*`, etc.
- Extensive operand and asm-parser hierarchy for immediates, memory operands, scaled offsets, branch/jump targets, inverted immediates, pointer registers.
- Core instruction templates: `ArithLogicR/I`, `Load/Store`, `CBranch*`, `Jump*`, `MultDivPseudo`, `ExtBase`, `InsBase`, atomic pseudo classes, etc.
- Concrete instruction inventory shown here covers base MIPS integer ALU, shifts/rotates, loads/stores, branches/jumps/calls/tailcalls, syscalls/traps, LL/SC, hi/lo operations, hazard barriers, TLB/cache ops, virtualization ops, many assembler macros, aliases, and base patterns.
- Includes at the end pull in major extension files, especially `MipsInstrFPU.td`.

Dependencies/integration:
- Depends directly on `MipsInstrFormats.td` for encoding classes and on generated compiler support via `include "MipsInstrCompiler.td"`.
- Supplies the opcode/property universe consumed later by `MipsInstrInfo.cpp` and other backend passes.
- Acts as the assembly/parser contract through `AsmOperandClass`, `Operand`, `DecoderMethod`, `EncoderMethod`, and `InstAlias` definitions.

Risks:
- This file is a dense mix of encoding selection, semantic patterns, parser behavior, pseudo-expansions, and feature gating; regressions can appear in codegen, asm parsing, disassembly, or hazard handling from one edit.
- Predicate combinations are highly subtractive (`NotMips32r6`, `NotInMicroMips`, `NotR5900`, etc.); missing one can wrongly expose instructions across ISA modes.
- Some operand/parser classes are easy to misuse because “relaxed” and offset/normalized forms intentionally overlap for diagnostics and alias support.
- Pseudo/macros often rely on C++ expansion hooks or post-RA lowering; the table itself does not guarantee the expansion path is safe.

Study notes:
- The file is most readable in layers: custom DAG nodes → predicates → operand classes → reusable instruction classes → concrete defs → aliases/patterns → includes.
- For backend behavior, focus on how properties like `isCTI`, `hasDelaySlot`, `mayLoad`, `DecoderMethod`, `BaseOpcode`, and predicate lists are attached.
- The final include list defines the true scope: this file is the root composition unit for standard MIPS, and `MipsInstrFPU.td` is only one slice of it.
