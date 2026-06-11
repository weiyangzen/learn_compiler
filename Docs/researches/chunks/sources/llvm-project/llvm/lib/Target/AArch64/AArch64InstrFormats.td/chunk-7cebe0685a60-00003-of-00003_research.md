## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64InstrFormats.td`

This chunk defines AArch64 TableGen instruction-format building blocks, aliases, and pseudos for compare-and-branch forms plus several newer architectural extension encodings.

Purpose:
Defines reusable `class` and `multiclass` templates that later instruction definitions can instantiate for AArch64 encodings, assembler syntax, aliases, scheduling metadata, and feature predicates.

Important symbols/configuration:
- `CmpBranchImmediate`, `CmpBranchImmediateAlias`, `CmpBranchRegisterAlias`: generate 32-bit/64-bit compare-and-branch instruction variants and assembler aliases using `!cast<Instruction>` / `!cast<Operand>`.
- `CmpBranchRegisterPseudo`, `CmpBranchExtRegisterPseudo`, `CmpBranchImmediatePseudo`: pseudo branch instructions marked `isBranch = 1` and `isTerminator = 1`, scheduled as `WriteBr`.
- `TokenAlias<".4B", ".4b">` etc.: permits uppercase vector size suffixes as aliases for lowercase forms.
- `BaseAtomicFPLoad` / `AtomicFPLoad`: FEAT Armv9.6 atomic floating-point load-format templates for `FPR64`, `FPR32`, and `FPR16`.
- `BaseAtomicFPStore` / `AtomicFPStore`: matching atomic floating-point store-format templates.
- `BaseSIMDThreeSameVectorFP8MatrixMul` / `SIMDThreeSameVectorFP8MatrixMul`: FP8 matrix multiply vector templates with patterns for `v8f16` and `v4f32`, gated by `[HasNEON, HasF8F16MM]` or `[HasNEON, HasF8F32MM]`.
- `SHUHInst`, `SHUH`, `STCPHInst`: Contention Management Hints / `FEAT_CMH` encodings.
- `TCHANGERegInst`, `TCHANGEImmInst`, `TENTERInst`, `TEXITInst`: Permission Overlays Extension 2 / `FEAT_S1POE2` encodings, including aliases that omit the `nb` hint operand by defaulting it to `0`.

Dependencies:
Uses LLVM TableGen target classes and operands visible by name only in this chunk, including `I`, `Pseudo`, `Sched`, `InstAlias`, `RegisterClass`, `ImmLeaf`, `GPR32`, `GPR64`, `GPR64sp`, `FPR16`, `FPR32`, `FPR64`, `V128`, `ccode`, `am_brcmpcond`, `simm8_32b`, `imm0_127`, `TIndexhint_op`, `CMHPriorityHint_op`, and feature predicates such as `HasNEON`, `HasF8F16MM`, `HasF8F32MM`.

Integration role:
These are not final standalone instruction declarations in most cases; they are format templates consumed elsewhere in AArch64 TableGen files. They drive instruction encoding bit layouts, assembler/disassembler aliases, SelectionDAG pattern matching, branch properties, and scheduling annotations used by LLVM’s AArch64 backend.

Risks:
- Bitfield assignments are ABI/toolchain critical; a single incorrect `Inst{}` range or constant silently changes machine encoding.
- Alias definitions rely on generated names like `insn # "Wri"` and operand names like `imm_ty # "_32b"`; naming mismatches will fail TableGen generation or produce missing aliases.
- Pseudo branch metadata must stay accurate because `isBranch` / `isTerminator` affect control-flow modeling.
- `Unpredictable{16-12}` marks reserved/unpredictable fields for some immediate forms; changing these constraints can affect assembler validation and disassembly behavior.
- Feature predicates on FP8 matrix multiply variants are essential to prevent instructions from being selected or accepted without architectural support.

Study notes:
This chunk is a good example of how LLVM models AArch64 instruction families compactly: base classes encode raw bit layouts, multiclasses fan out register-size or element-size variants, aliases define accepted assembly spellings, and pseudos expose compiler-internal forms that may later lower to real encodings.
