## `sources/llvm-project/llvm/lib/Target/AMDGPU/VOPCInstructions.td`
- Purpose: TableGen source for AMDGPU `VOPC` compare/class instructions, covering pseudo ops, real encodings, aliases, DAG patterns, DPP/SDWA variants, and per-generation opcode mappings.
- Important symbols:
  - `VOPCe`, `VOPC_SDWAe`, `VOPC_SDWA9e`: base bit encodings for 32-bit VOPC and SDWA forms.
  - `VOPC_Profile`, `VOPC_NoSdst_Profile`, `_t16`/`_fake16` multiclasses: operand/regclass/asm policy for normal vs no-`sdst` compares and true16/fake16 modes.
  - `VOPC_Pseudo`, `VOPC_Real`, `VOPC_SDWA_Pseudo`, `VOPCInstAlias`: split pseudo selection patterns from concrete ISA encodings and assembler spellings.
  - `VOPC_Pseudos`, `VOPCX_Pseudos`: generate `v_cmp*` and `v_cmpx*` families, including `nosdst` EXEC-writing forms.
  - `ICMP_Pattern`, `FCMP_Pattern`, `VOPCClassPat64*`: SelectionDAG lowering patterns for integer compare, FP compare, and `fp_class`.
- Dependencies and integration:
  - Builds on `VOPProfile`, `VOP3_Pseudo`, DPP/SDWA helpers, register classes, predicates, and encoding helpers defined elsewhere in AMDGPU TableGen.
  - Included from `VOPInstructions.td`, so it contributes directly to instruction definitions, asm parsing/printing, decoder tables, and DAG selection for AMDGPU backends.
- Configuration/detail notes:
  - Wave-size-sensitive aliases expose `vcc_lo` for wave32 and `vcc` for wave64.
  - `DefExec`/`DefVcc` flags separate pure compare-result writes from EXEC-masking `cmpx` behavior.
  - GFX6/7, VI, GFX10, GFX11+, and true16/fake16 variants are all encoded explicitly with separate opcode blocks.
- Risks:
  - Heavy macro generation and repeated per-generation opcode tables make drift easy.
  - `HasNoSdstCMPX`, true16 predicates, and `postEncodeVOPCX` are subtle control points; mistakes here would affect assembler syntax or EXEC/VCC side effects.
  - DPP/DPP8/SDWA availability is predicate-driven and easy to misconfigure.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/VOPDInstructions.td`
- Purpose: Defines AMDGPU dual-issue `VOPD` and `VOPD3` encodings plus the generated instruction matrix for valid X/Y instruction pairings on GFX11+.
- Important symbols:
  - `VOPDe`, `VOPD_MADKe`, `VOPD3e`: raw 64/96-bit encodings for dual instructions, MADK duals, and promoted VOPD3 forms.
  - `GFXGenD`: extends `GFXGen` with allowed X/Y pseudo instruction lists and a subtarget predicate.
  - `VOPD_Base`, `VOPD`, `VOPD_MADK`, `VOPD3`: shared instruction classes for ordinary dual issue, literal-bearing MADK duals, and promoted 3-source forms.
  - `VOPDPseudosCommon`, `VOPDYOnlyPseudos*`, `VOPD3X/Y*`: hard-coded legal component sets by generation.
  - `getRenamed`, `getOpcMap`: normalize printed mnemonic names and special-case opcode naming.
- Dependencies and integration:
  - Relies on `VOP_Pseudo`, `VOPProfile`, `VOPD_Component`, `GFXGen`, and pseudo operand/asm fragments defined in `VOPInstructions.td` and the included VOP* subfiles.
  - The `foreach` cartesian-product generation means this file is the main producer of concrete `V_DUAL_*` instruction definitions.
- Configuration/detail notes:
  - `WaveSizePredicate = isWave32` is forced in `VOPD_Base`; visible code only defines VOPD for wave32.
  - `hasSrc2AccX/Y` ties `src2` to `dst` for accumulator-style ops like `v_fmac_f32` and `v_dot2c_*`.
  - MADK pairings switch to 96-bit encodings and special literal operand layouts.
- Risks:
  - The instruction set is assembled through string lists and nested `foreach` loops; valid/invalid pairing bugs would be hard to audit manually.
  - Renaming and opcode-map logic is string-based, not type-based.
  - Combinatorial generation can mask accidental overgeneration or missing exclusions.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/VOPInstructions.td`
- Purpose: Core AMDGPU VOP infrastructure file. It defines common pseudo/real instruction classes, VOP3/SDWA/DPP/DPP8 encodings, pattern generators, and metadata tables, then includes the VOPC/VOP1/VOP2/VOP3/VOP3P/VOPD instruction files.
- Important symbols:
  - `LetDummies`, `VOP`, `VOP_Pseudo`, `VOP_Real`, `VOP3_Pseudo`, `VOP3_Real`: the base class hierarchy used across all vector op families.
  - Encoding classes: `VOP3a*`, `VOP3e*`, `VOP3be*`, `VOP3Pe*`, `VOP_SDWA*`, `VOP_DPP*`, `VOP3_DPP*`, `VOP_DPP8*`.
  - Pattern builders: `getVOP3ModPat`, `getVOP3OpSelPat`, `getVOP3ClampPat`, `getVOP3MAIPat`, `VOPPatGen`, `VOPPatOrNull`.
  - Feature/profile wrappers: `VOP3Features`, `VOP3_Profile*`, `VOP3Inst*`, and many per-generation “Realtriple” multiclasses.
  - Generated metadata tables: `VOP1InfoTable`, `VOP2InfoTable`, `VOP3InfoTable`, `VOPC64DPPTable`, `VOPTrue16Table`, `DPMACCInstructionTable`.
- Dependencies and integration:
  - Central dependency hub for AMDGPU TableGen; downstream files consume these classes to define actual instructions.
  - Includes the family-specific files at the end, so this file is effectively the assembly point for VOP instruction generation.
- Configuration/detail notes:
  - Encodings vary materially across GFX6/7, VI, GFX10, GFX11/12/13, true16/fake16, FP8 byte-select, MAI/WMMA-like packed paths, and DPP/DPP8/SDWA forms.
  - `PostEncoderMethod` is selectively attached for operand-hole repair or no-dst postprocessing.
  - `ClassPat` helpers wire `is_fpclass` DAG nodes to VOPC class instructions.
- Risks:
  - This is a high-complexity foundational file; bitfield placement or predicate mistakes propagate widely.
  - Many behaviors are encoded through boolean profile flags, so cross-feature interactions are hard to reason about locally.
  - Generic tables depend on class naming conventions and fields staying stable.

## `sources/llvm-project/llvm/lib/Target/ARC/ARC.h`
- Purpose: Top-level ARC backend interface header exposing pass factory and pass-initialization entry points.
- Important symbols:
  - Pass creators: `createARCISelDag`, `createARCExpandPseudosPass`, `createARCOptAddrMode`, `createARCBranchFinalizePass`.
  - Initialization hooks: `initializeARCAsmPrinterPass`, `initializeARCDAGToDAGISelLegacyPass`.
  - Forward declarations for `ARCTargetMachine`, `FunctionPass`, `PassRegistry`.
- Dependencies and integration:
  - Includes `ARCMCTargetDesc.h` and `llvm/Target/TargetMachine.h`.
  - Used as the shared declaration surface between ARC backend implementation files and pass pipeline setup.
- Risks:
  - Thin interface only; correctness depends entirely on matching definitions elsewhere.

## `sources/llvm-project/llvm/lib/Target/ARC/ARC.td`
- Purpose: ARC target TableGen entry point declaring subtarget features, including core target description files, and registering the target.
- Important symbols:
  - `FeatureNORM`: toggles `Xnorm` support.
  - Includes: `ARCRegisterInfo.td`, `ARCInstrInfo.td`, `ARCCallingConv.td`.
  - `defm : RemapAllTargetPseudoPointerOperands<GPR32>;`
  - `Proc` processor class and `def : Proc<"generic", []>;`
  - `def ARC : Target { let InstructionSet = ARCInstrInfo; }`
- Dependencies and integration:
  - Pulls in LLVM’s generic `Target.td`.
  - Acts as the ARC backend’s top-level TableGen aggregation point.
- Study notes:
  - Visible configuration is intentionally minimal: one feature flag, one generic processor, and the `InstrInfo` binding.
- Risks:
  - Backend-wide behavior is mostly indirect through included `.td` files, so local edits here have broad fan-out.

## `sources/llvm-project/llvm/lib/Target/ARC/ARCAsmPrinter.cpp`
- Purpose: ARC `AsmPrinter` implementation lowering `MachineInstr` to `MCInst` and streaming GNU-style ARC assembly.
- Important symbols:
  - `ARCAsmPrinter : AsmPrinter`
  - `ARCMCInstLower MCInstLowering`
  - `emitInstruction`: verifies predicates, lowers to `MCInst`, emits to streamer.
  - `runOnMachineFunction`: enforces 4-byte function alignment.
  - `LLVMInitializeARCAsmPrinter`: target registration hook.
- Dependencies and integration:
  - Uses `ARC_MC::verifyInstructionPredicates`, `ARCMCInstLower`, `ARCInstPrinter`, and standard LLVM MC/CodeGen printer infrastructure.
  - Registered as the ARC asm-printer pass via `INITIALIZE_PASS` and `RegisterAsmPrinter`.
- Study notes:
  - Only explicit opcode special case is `ARC::DBG_VALUE`, which is asserted unreachable here.
  - `runOnMachineFunction` delegates everything else to base `AsmPrinter`.
- Risks:
  - `SmallString`/`raw_svector_ostream` are created but unused.
  - Predicate verification is a hard gate; bad feature bits or opcode tables will fail here.

## `sources/llvm-project/llvm/lib/Target/ARC/ARCBranchFinalize.cpp`
- Purpose: Late ARC machine pass that replaces pseudo conditional branches with either direct `BRcc_*` forms or explicit `CMP` + `Bcc` sequences.
- Important symbols:
  - `ARCBranchFinalize : MachineFunctionPass`
  - `getCCForBRcc`: maps full ARC condition codes to the restricted 3-bit `BRcc` encoding (`EQ/NE/LT/GE/LO/HS` only).
  - `isBRccPseudo`, `getBRccForPseudo`, `getCmpForPseudo`: pseudo classification helpers.
  - `replaceWithBRcc`, `replaceWithCmpBcc`: actual rewriting routines.
  - `runOnMachineFunction`: estimates total function size and rewrites pseudo branches.
- Dependencies and integration:
  - Uses `ARCInstrInfo`, `ARCInfo` condition-code constants, `MachineInstrBuilder`, `TargetInstrInfo`, and LLVM pass initialization.
  - Intended as a post-isel branch legalization/finalization step.
- Study notes:
  - The rewrite chooses `BRcc` only when the whole estimated function size fits `isInt<9>(MaxSize)` and the condition code is one of the six supported branch conditions.
  - Otherwise it falls back to `CMP_rr/CMP_ru6` followed by `Bcc`.
- Risks:
  - `Changed` is initialized `false` and never set `true`, so the pass reports no changes even when it rewrites instructions.
  - `BlockToPCMap` and recorded per-branch PCs are unused in the final decision; range is based on whole-function `MaxSize`, not actual branch distance.
  - `MachineDominatorTreeWrapperPass` is declared as a dependency but not used in visible code.

## `sources/llvm-project/llvm/lib/Target/ARC/ARCCallingConv.td`
- Purpose: ARC calling convention and callee-saved register description.
- Important symbols:
  - `RetCC_ARC`: returns `i32/i64` in `R0`-`R3`, otherwise spills to 4-byte-aligned stack slots (`8` bytes for `i64`, `4` for `i32`).
  - `CC_ARC`: promotes `i8/i16` to `i32`, passes first integer args in `R0`-`R7`, then spills to stack.
  - `CSR_ARC`: callee-saved set is `R13`-`R25` plus `GP` and `FP`.
- Dependencies and integration:
  - Consumed by ARC lowering/CC assignment generated from TableGen.
- Risks:
  - No visible handling for non-integer/floating/vector types in this excerpt; only the shown integer rules are explicit here.

## `sources/llvm-project/llvm/lib/Target/ARC/ARCExpandPseudos.cpp`
- Purpose: ARC machine pass that expands selected pseudo instructions into concrete instruction sequences.
- Important symbols:
  - `ARCExpandPseudos : MachineFunctionPass`
  - `getMappedOp`: maps `ST_FAR`/`STH_FAR`/`STB_FAR` pseudos to real store opcodes.
  - `expandStore`: materializes far-address store via `ADD_rru6` or `ADD_rrlimm` into a temp virtual register, then emits a store with offset `0`.
  - `expandCTLZ`: lowers `CTLZ` to `FLS_f_rr`, conditional move of `32` on `EQ`, then conditional reverse-subtract from `31` on `NE`.
  - `expandCTTZ`: lowers `CTTZ` to `FFS_f_rr` plus conditional move of `32` on `EQ`.
- Dependencies and integration:
  - Uses `ARCInstrInfo`, `ARCRegisterInfo`, `ARCSubtarget`, ARC condition codes from `ARCInfo`, and LLVM `MachineInstrBuilder`.
  - Intended as a post-isel cleanup/legalization pass for pseudos not directly encodable.
- Study notes:
  - Expansion is done in-place while iterating, with `NMBBI` saved before mutation.
  - New temporaries are allocated in `ARC::GPR32RegClass`.
- Risks:
  - No explicit preservation/transfer of extra flags beyond visible operands when rewriting.
  - Only three store pseudos and two bit-count pseudos are handled; unsupported pseudos simply fall through.
