## `sources/llvm-project/llvm/lib/Target/AMDGPU/DSInstructions.td`
- Purpose: TableGen source for AMDGPU DS/LDS/GDS instructions. It defines pseudo forms, real encodings across GFX generations, SelectionDAG patterns, mnemonic aliases, and generation-specific behavior for atomics, reads/writes, permutes, GWS, BVH stack ops, transpose loads, and newer barrier/async instructions.
- Core structure:
  - `DS_Pseudo` is the semantic template: common flags (`DS=1`, `LGKM_CNT=1`, `SchedRW=[WriteLDS]`, default `mayLoad/mayStore=1`), operand-shape booleans (`has_vdst`, `has_addr`, `has_data0/1`, `has_offset*`, `has_gds`, `has_m0_read`), and implicit `Uses` selection based on `M0`.
  - `DS_Real` maps a pseudo to 64-bit machine encoding fields (`vdst`, `gds`, `addr`, `data0/1`, `offset0/1`) and computes `acc` for AGPR/VGPR selection from operand classes.
  - Operand-shape helper classes (`DS_1A1D_NORET`, `DS_1A2D_RET`, `DS_1A_RET`, `DS_0A_RET`, `DS_GWS`, `DS_BVH_STACK`, etc.) encode common instruction families; multiclasses generate `_gfx9`, `_agpr`, `_t16`, and no-`M0` variants.
- Important configuration and symbols:
  - Subtarget predicates gate availability: `HasLDSFPAtomicAddF32`, `HasLdsAtomicAddF64`, `HasAtomicDsPkAdd16Insts`, `HasDsSrc2Insts`, `isGFX11Plus`, `isGFX12Plus`, `isGFX1250Plus`, `HasLdsBarrierArriveAtomic`, `HasTransposeLoadF4F6Insts`, `HasImageInsts`.
  - True16 handling is encoded with `True16Predicate`, `True16D16Table`, `_t16` pseudos, and D16-specific patterns.
  - DS compare-swap semantics split by generation: pre-GFX11 uses `DS_CMPST_*`; GFX11+ uses `DS_CMPSTORE_*` with operand order changes reflected later in patterns.
- Dependencies and integration role:
  - Depends heavily on AMDGPU backend TableGen infrastructure: `InstSI`, `SIMCInstr`, `GCNPat`, register operand classes (`VGPROp_*`, `AVLdSt_*`), predicate fragments, and helper metafunctions like `getEquivalentAGPROperand`, `OperandIsVGPR`, `getVregSrcForVT`.
  - Feeds both assembler/disassembler tables and instruction selection. The `TSFlags`, named operands, aliases, and encoding-family splits are directly consumed by MC/disassembler logic.
- Risks and sharp edges:
  - Many instruction names map to different real mnemonics by generation (`ds_write_*` vs `ds_store_*`, float min/max renamed to `*_num_*` on GFX12/13).
  - `m0` requirements are modeled via pseudo variants; using the wrong `_gfx9`/non-`_gfx9` form changes implicit uses and matching.
  - Compare-swap operand order differs across generations; selection patterns explicitly compensate for that.
  - AGPR/VGPR dual forms rely on `acc` and operand-class inference; mistakes here are encoding bugs, not just printing issues.
- Study notes:
  - Read in layers: `DS_Pseudo`/`DS_Real` first, then shape classes, then instruction `defm`s, then the pattern blocks, then the generation-specific real-encoding multiclasses at the end.
  - The end of file is the opcode map: if you need actual binary op values, start from `Base_DS_Real_*` and the `defm DS_* : DS_Real_*<op>` blocks.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/Disassembler/AMDGPUDisassembler.cpp`
- Purpose: Runtime MC disassembler for AMDGPU ISA plus AMDHSA kernel-descriptor decoding. It turns raw bytes into `MCInst`s, patches in synthetic operands the decoder tables omit, resolves literals/immediates/register classes, and prints kernel descriptor directives for `.kd` symbols.
- Main flow:
  - Constructor initializes subtarget-dependent state, validates supported ISAs (VI/GFX10+ here), and interns UC version symbolic expressions used by version immediates.
  - `getInstruction` is the decode dispatcher. It tries 128-bit, 96-bit, 64-bit, then 32-bit decode tables depending on subtarget/features, rewinding `Bytes` between attempts.
  - After table decode, it runs fixup passes: `decodeImmOperands`, DPP/VOP/DPP8 conversions, DS `gds` insertion, cache policy defaults, TFE/SWZ placeholders, MIMG widening/shrinking, tied operand repair, literal handling for FMA-any-K, and validation like GFX12 buffer offset non-negativity.
- Important symbols and behavior:
  - Decoder helpers/macros (`DECODE_OPERAND_*`, `decodeSrcOp`, `decodeAV10`, `decodeSrcRegOrImm*`) bridge raw bitfields to operand classes and inline constants.
  - `decodeLiteralConstant`, `decodeMandatoryLiteralConstant`, `decodeLiteral64Constant`, and `decodeImmOperands` reconstruct inline/literal immediates according to operand type, including BF16/F16/V2FP16 special cases.
  - `convertMIMGInst` is a major normalization pass: it recomputes `vdata`/`vaddr` register tuple widths from dmask, D16, TFE, NSA mode, dimension, and addressing mode, then swaps opcode and register classes accordingly.
  - `convertTrue16OpSel`, `collectVOPModifiers`, `convertVOP3DPPInst`, `convertVOP3PDPPInst`, `convertVOPCDPPInst`, `convertMacDPPInst` repair synthetic operands not fully represented in raw encodings.
  - Kernel-descriptor support lives in `decodeKernelDescriptor*`, `decodeCOMPUTE_PGM_RSRC{1,2,3}`, `onSymbolStart`, and helpers that validate reserved bits/bytes and emit `.amdhsa_*` directives.
- Dependencies and integration role:
  - Consumes generated tables from `AMDGPUGenDisassemblerTables.inc`.
  - Uses `MCInstrInfo`, `MCRegisterInfo`, `MCSubtargetInfo`, `AMDGPUMCExpr`, `AMDGPUAsmUtils`, `AMDGPUBaseInfo`, `AMDHSAKernelDescriptor`, and ELF symbol typing.
  - Integrates with `TargetRegistry` via `LLVMInitializeAMDGPUDisassembler`, and with symbolic branch labeling through `AMDGPUSymbolizer`.
- Risks and sharp edges:
  - Decode correctness is highly feature-order-dependent; `getInstruction` relies on careful table ordering to resolve overlapping encodings.
  - `Bytes` and `HasLiteral/Literal` are mutable decode state; many helpers assume correct sequencing and rewind discipline.
  - Some instruction families need post-decode opcode replacement (`MIMG`, MFMA/WMMA f8f6f4 variants). Missing a fixup yields round-trip mismatches rather than outright failure.
  - DS/GFX11+ and GFX12 rules are encoded both in tables and fixups; the disassembler compensates for absent encoded operands by inserting defaults, which can hide malformed binaries unless explicit validation exists.
- Study notes:
  - For instruction decode issues, trace `getInstruction` first, then the relevant `convert*` pass, then the operand decoders.
  - For kernel descriptor work, read `decodeKernelDescriptorDirective` together with `decodeCOMPUTE_PGM_RSRC{1,2,3}`; that is effectively the disassembly policy for AMDHSA metadata.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/Disassembler/AMDGPUDisassembler.h`
- Purpose: Public declaration of the AMDGPU disassembler and symbolizer classes used by the MC layer.
- Important symbols:
  - `AMDGPUDisassembler` owns `MCInstrInfo`, references `MCRegisterInfo`/`MCAsmInfo`, tracks decode state (`Bytes`, `Literal`, `HasLiteral`, `EnableWavefrontSize32`, `CodeObjectVersion`), and exposes the decode/fixup helpers implemented in the `.cpp`.
  - `tryDecodeInst` templates abstract table-driven decoding for 32/64/96/128-bit instruction words.
  - Kernel-descriptor entry points are explicit: `onSymbolStart`, `decodeKernelDescriptor`, `decodeKernelDescriptorDirective`, and `decodeCOMPUTE_PGM_RSRC{1,2,3}`.
  - `AMDGPUSymbolizer` overrides branch-symbol insertion and records referenced addresses.
- Dependencies and integration role:
  - Depends on LLVM MC disassembler interfaces plus AMDGPU `SIDefines.h`.
  - This header is the contract between generated table decoders, the AMDGPU target registration code, and the concrete implementation in `AMDGPUDisassembler.cpp`.
- Risks and study notes:
  - Many helpers are public only because table-generated decoder code needs access; this widens the surface area and makes naming consistency important.
  - The class exposes numerous subtarget predicates (`isGFX*`, `hasArchitectedFlatScratch`, `isBufferInstruction`) that encode policy assumptions used throughout decoding; behavioral changes often require coordinated updates in both declaration and implementation.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/Disassembler/CMakeLists.txt`
- Purpose: Builds the `LLVMAMDGPUDisassembler` component library from `AMDGPUDisassembler.cpp`.
- Important configuration:
  - Adds both current binary/source parent directories to include paths, which is typical for generated table includes and sibling target headers.
  - Links against `AMDGPUDesc`, `AMDGPUInfo`, `AMDGPUUtils`, `CodeGenTypes`, `MC`, `MCDisassembler`, and `Support`.
  - Registers the library as part of the `AMDGPU` LLVM component.
- Integration role:
  - This is the build glue that makes the disassembler available to LLVM’s MC/disassembly pipeline and ensures generated tables and target metadata libraries are linked.
- Risk/study note:
  - If new decode helpers start depending on additional target-side utilities, this file is where missing link-component errors surface first.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/EXPInstructions.td`
- Purpose: TableGen definitions for export instructions (`exp` / `export`) across AMDGPU generations, including pseudo ops, real encodings, and SelectionDAG patterns for regular, row-enabled, done, and compressed forms.
- Core structure:
  - `EXPCommon` defines shared operand layout (`tgt`, four sources, `vm`, `compr`, `en`), flags (`EXP=1`, `EXP_CNT=1`, `DisableWQM=1`), and implicit uses (`EXEC`, plus `M0` when `row` is set).
  - `EXP_Pseudo` is the codegen-only semantic form.
  - `EXP_Real_ComprVM` models pre-GFX11 encoding/assembly with `compr` and `vm` modifiers.
  - `EXP_Real_Row` models GFX11+ row-enabled encoding/assembly with `row_en`.
- Important configuration:
  - `HasExportInsts` gates the pseudo definitions.
  - Pre-GFX11: `EXP`/`EXP_DONE` have real forms for SI, VI, GFX10.
  - GFX11+ adds `EXP_ROW` and `EXP_ROW_DONE`.
  - GFX12+/GFX13 also introduce `export` syntax via `VEXPORT_Real`, with `MnemonicAlias<"exp","export">`.
- Dependencies and integration role:
  - Depends on AMDGPU instruction base classes (`InstSI`, `SIMCInstr`, `EXPe_*`) and intrinsic pattern nodes `int_amdgcn_exp`, `int_amdgcn_exp_row`, `int_amdgcn_exp_compr`.
  - Supplies both encoding-family-specific assembly/disassembly metadata and instruction-selection patterns from intrinsics to target instructions.
- Risks and study notes:
  - Semantics shift with generation: GFX11+ moves from `vm/compr` style to row-enabled forms and implicit `M0` use.
  - `done` affects `mayLoad`, which is easy to overlook but matters for scheduling/barrier modeling.
  - Start with `EXPCommon`, then compare `EXP_Real_ComprVM` vs `EXP_Real_Row`; that captures the architectural transition.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/EvergreenInstructions.td`
- Purpose: TableGen definitions for legacy R600/Evergreen/Cayman-era instructions. It covers RAT memory ops, VTX reads, LDS atomics/loads/stores, ALU bitfield ops, export patterns, and control-flow clauses for VLIW GPUs predating GCN.
- Core structure and important symbols:
  - Predicates `isEG` and `isEGorCayman` partition Evergreen-only vs Evergreen/Cayman-shared instruction sets.
  - RAT classes (`CF_MEM_RAT`, `CF_MEM_RAT_CACHELESS`, `RAT_ATOMIC`) define global memory/atomic ops; patterns map older global atomic SDNodes to RAT instructions.
  - `VTX_READ_*_eg` defines typed fetches for parameter/constant/global memory spaces with fixed formats and fetch counts.
  - `R600_LDS*` classes define LDS instructions with explicit low-level word packing and operand forms (`1A`, `1A1D`, `1A2D`, return/no-return).
  - ALU features include `BFE_UINT_eg`, `BFE_INT_eg`, `BFI_INT_eg`, `BFM_INT_eg`, `MULADD_UINT24_eg`, `BIT_ALIGN_INT_eg`, and conversion ops; many have hand-written DAG combines/patterns for idioms like masks, `fcopysign`, SHA-256 functions, and truncation workarounds.
- Dependencies and integration role:
  - Depends on the older R600 backend hierarchy (`InstR600`, `R600_*` word encoders, `EG_CF_RAT`, `VTX_READ`, export helpers, AMDGPU-specific SDNodes).
  - Encodes both binary layout and selection logic for the pre-GCN AMDGPU backend, including custom inserter requirements and hazard-related constraints.
- Risks and sharp edges:
  - Many patterns are workaround-driven, e.g. `FLT_TO_INT_eg`/`FLT_TO_UINT_eg` force `TRUNC`, and `VTX_READ_32_eg` adds a register constraint to avoid observed hangs.
  - LDS/RAT instructions use custom inserters and nontrivial subregister packing; correctness depends on backend-specific lowering conventions not visible here.
  - This file mixes architecture-specific encoding with performance/bug workaround patterns, so semantic intent is not always obvious from mnemonics alone.
- Study notes:
  - Separate the file mentally into subsystems: RAT/global atomics, vertex fetch, LDS, ALU/bitfield idioms, export/CF.
  - For modern AMDGPU work, this is mostly historical/legacy backend coverage, but it is still ABI-relevant for old code generation and disassembly support.
