## `sources/llvm-project/llvm/lib/Target/AMDGPU/AsmParser/CMakeLists.txt`
- Builds the `LLVMAMDGPUAsmParser` component library from a single implementation file: `AMDGPUAsmParser.cpp`.
- Link-time dependencies are LLVM AMDGPU descriptor/info/util layers plus generic MC/parser infrastructure: `AMDGPUDesc`, `AMDGPUInfo`, `AMDGPUUtils`, `CodeGenTypes`, `MC`, `MCParser`, `Support`, `TargetParser`.
- `ADD_TO_COMPONENT AMDGPU` makes this parser library part of the broader AMDGPU target component, so assembler parsing is packaged with the rest of the backend.
- Integration role: this is the build entry point for AMDGPU assembly parsing; the actual parser logic is elsewhere, but this file defines the component boundary and required lower layers.
- Risk/study note: because the library is thinly declared here, dependency changes in `AMDGPUAsmParser.cpp` must be mirrored in `LINK_COMPONENTS` or the target will fail to link.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/BUFInstructions.td`
- Purpose: this is the main TableGen source for AMDGPU buffer-memory instructions, covering `MUBUF`, `MTBUF`, scratch-buffer forms, direct/intrinsic selection patterns, per-generation encodings, mnemonic aliases, and searchable metadata tables.
- Core address-selection entry points are `ComplexPattern`s such as `MUBUFAddr64`, `MUBUFOffset`, `MUBUFScratchOffen`, `MUBUFScratchOffset`, and `BUFSOffset`; these connect SelectionDAG address forms to instruction variants.
- `BUFAddrKind` plus helpers like `getAddrName` normalize the five addressing modes (`Offset`, `OffEn`, `IdxEn`, `BothEn`, `Addr64`) used throughout pseudo/real instruction generation.
- `BUF_Pseudo` is the shared base for buffer pseudos. It centralizes flags such as `offen`, `idxen`, `addr64`, `lds`, cache-policy operand presence, `elements`, `IsBufferInv`, scheduling (`WriteVMEM`), and operand-table generation.
- `MTBUF_Pseudo`/`MUBUF_Pseudo` specialize that base. `MUBUF_Pseudo` adds `AsmMatchConverter = "cvtMubuf"` and `usesCustomInserter = 1`, signaling custom asm parsing/lowering behavior. `MTBUF_Pseudo` derives `BaseOpcode` from format-normalized names.
- Large multiclass families generate the instruction matrix:
  - loads/stores: `MUBUF_Pseudo_Loads`, `MUBUF_Pseudo_Stores`, `MTBUF_Pseudo_Loads`, `MTBUF_Pseudo_Stores`
  - atomics: `MUBUF_Pseudo_Atomics_NO_RTN`, `_RTN`, and combined `_Atomics`
  - true16/D16 variants: `*_t16`, `True16Predicate`, `True16D16Table`
  - LDS-buffer and scratch/private-memory forms via dedicated load/store pattern multiclasses.
- Pattern coverage is extensive: generic `load_global`/`store_global`, sign/zero-ext byte/short loads, scratch/private access, formatted buffer intrinsics (`SIbuffer_*`, `SItbuffer_*`), TFE forms, and atomic DAG nodes all lower through this file.
- Subtarget gating is pervasive and semantically important: examples include `HasFormattedMUBUFInsts`, `HasMTBUFInsts`, `HasPackedD16VMem`, `HasUnpackedD16VMem`, `HasD16LoadStore`, `HasUnrestrictedSOffset`, `isGFX6...isGFX13`, `HasAtomic*` feature predicates. The same logical opcode often expands into different encodings or names by generation.
- Encoding definitions are split by ISA family:
  - legacy 64-bit encodings for GFX6/7/8/9/10/11 with family-specific bit assignments,
  - `VBUFFER_Real` 96-bit encodings for GFX12/GFX13,
  - separate handling for MUBUF vs MTBUF and for renamed mnemonics on newer ISAs.
- Alias classes (`Mnem_gfx11_gfx12`, `Mnem_gfx13`, etc.) preserve assembler compatibility across renamed instructions like `buffer_load_b32` vs older pseudo names.
- `MUBUFInfoTable` / `MTBUFInfoTable` and their `SearchIndex` definitions generate searchable metadata keyed by opcode or `(BaseOpcode, elements)`. Integration role: consumers can recover instruction properties without re-encoding TableGen logic manually.
- Main risks:
  - the file is highly combinatorial; small flag changes can silently affect hundreds of generated opcodes/patterns,
  - naming conventions (`NAME`, suffixes like `_OFFSET`, `_VBUFFER`, `_RTN`, `_TFE`) are load-bearing,
  - generation-specific aliasing/renaming makes round-trip asm/disasm fragile,
  - cache-policy and D16/true16 feature interactions are easy places for regressions.
- Study notes: start from `BUF_Pseudo`, then trace one family end-to-end (for example `BUFFER_LOAD_DWORD`) through pseudo generation, DAG patterns, real encodings, and `MUBUFInfoTable`; that reveals the overall architecture.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/CMakeLists.txt`
- Purpose: top-level build definition for the AMDGPU target backend and its TableGen outputs.
- It defines component group `AMDGPU`, then runs TableGen over `AMDGPU.td`, `AMDGPUGISel.td`, and `R600.td` to produce assembler matcher/writer, calling convention, DAG isel, disassembler tables, instruction info, code emitter, pseudo lowering, register bank/info, SDNode info, searchable tables, subtarget info, and GlobalISel combiner outputs.
- `add_public_tablegen_target(AMDGPUCommonTableGen)` exposes those generated files for downstream target pieces.
- `add_llvm_target(AMDGPUCodeGen ...)` builds the main backend library from a very large source list spanning:
  - AMDGPU/GCN codegen, scheduling, lowering, legalizer, GlobalISel, metadata, hazard handling, MIR formatting, memory utilities,
  - legacy `R600*` backend pieces,
  - SI-specific passes and instruction support.
- Link dependencies show the backend’s integration surface: AMDGPU desc/info/utils plus broad LLVM subsystems including `CodeGen`, `GlobalISel`, `MC`, `MIRParser`, `Passes`, `SelectionDAG`, `TargetParser`, and optimization/analysis libraries.
- Subdirectories `AsmParser`, `Disassembler`, `MCA`, `MCTargetDesc`, `TargetInfo`, and `Utils` split out ancillary AMDGPU target components.
- Integration role: this file is the build graph root for AMDGPU target codegen; any new `.td` output or backend source usually needs registration here.
- Risk/study note: the file couples build correctness to generated artifacts very tightly. Missing a `tablegen(...)` output or source registration causes opaque compile/link failures elsewhere.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/CaymanInstructions.td`
- Purpose: Cayman-only (`isCayman`) instruction definitions for the older R600-family backend, including arithmetic, RAT memory ops, VTX fetches, and selection patterns.
- `isCayman : Predicate<"Subtarget->hasCaymanISA()">` gates the entire file; nothing here is shared with newer GCN/GFX buffer instruction logic.
- Arithmetic coverage includes Cayman-specific forms like `MULADD_INT24_cm`, `MUL_INT24_cm`, reciprocal/log/exp/trig ops, `DIV_cm`, and emulated `AMDGPUurecip` lowering through `RECIP_IEEE_cm` plus a scaling multiply constant.
- `CF_END_CM` defines a Cayman clause terminator with explicit zeroed control fields.
- `RAT_STORE_DWORD*` and `RAT_STORE_TYPED_cm` define global-memory/RAT store operations; the notable quirk is `eop = 0` because Cayman does not use that bit.
- `VTX_READ_cm` is the shared fetch template for parameter/constant/global memory reads. It hardcodes many fetch control bits and writes `Word0` into `Inst{31-0}`.
- Concrete fetch ops (`VTX_READ_8_cm`, `_16_`, `_32_`, `_64_`, `_128_`) differ mainly in destination register class, channel masks, and `DATA_FORMAT`. `VTX_READ_32_cm` adds a register constraint tying source pointer and destination to avoid observed hangs; `VTX_READ_128_cm` documents a similar hazard without enforcing it.
- Integration role: the many `R600Pat` definitions connect address-space-specific DAG nodes (`vtx_id1_*`, `vtx_id2_*`, `vtx_id3_*`) to Cayman fetch instructions, so SelectionDAG lowering for R600/Cayman depends on these exact mappings.
- Risks:
  - this is legacy hardware-specific code with documented hardware hazard workarounds,
  - instruction semantics are partly encoded via magic numeric formats/opcodes,
  - missing or incorrect constraints can cause GPU hangs rather than clean compiler failures.
- Study note: read `VTX_READ_cm` and the three address-space pattern blocks together; they show the R600 backend’s older fetch-oriented memory model clearly.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/DSDIRInstructions.td`
- Purpose: TableGen definitions for LDS/VDS direct-load instructions, with GFX11 `LDSDIR` encoding and GFX12+ `VDSDIR` encoding.
- Encoding classes:
  - `LDSDIRe` defines a 32-bit format with `attrchan`, `attr`, `waitvdst`, and `vdst`,
  - `VDSDIRe` extends that with `waitvsrc` and uses bit 23 for it.
- Helper classes `LDSDIR_getIns` / `VDSDIR_getIns` and `LDSDIR_getAsm` / `VDSDIR_getAsm` switch operand/asm shape based on whether the instruction is “direct” or attribute-based (“param”).
- `DSDIR_Common` centralizes behavior: `LDSDIR = 1`, `mayLoad = 1`, `SchedRW = [WriteLDS]`, uses `[M0, EXEC]`, and emits to `VGPR_32:$vdst`.
- `DSDIR_Pseudo` creates codegen-only pseudos; `DSDIR_Real` turns those into real ISA instructions while copying `SubtargetPredicate`.
- Pseudo op sets are split by generation:
  - GFX11: `LDS_DIRECT_LOAD`, `LDS_PARAM_LOAD`
  - GFX12+ (except 12.50 in the pseudo pattern gate): `DS_DIRECT_LOAD`, `DS_PARAM_LOAD`
- DAG patterns lower `int_amdgcn_lds_direct_load` and `int_amdgcn_lds_param_load` intrinsics directly to these pseudos, with fixed wait arguments in the pattern (`0` and `1` values are visible in the emitted operands).
- Real encodings are emitted by `DSDIR_Real_gfx11` and `DSDIR_Real_gfx12_gfx13`; the latter reuses a generic `multiclass DSDIR_Real<GFXGen Gen, bits<2> op>`.
- `AMDGPUMnemonicAlias` entries map old `lds_*` spellings to new `ds_*` spellings on GFX12+, preserving assembler compatibility across ISA naming changes.
- Risks/study notes:
  - semantics differ subtly by generation because GFX12+ adds `waitvsrc`,
  - the file relies on predeclared `GFX12Gen`/`GFX13Gen` abstractions and operand types like `WaitVDST`, `InterpAttr`, `WaitVMVSrc`,
  - this is a compact file; tracing pseudo -> intrinsic pattern -> real encoding is straightforward and a good entry point for understanding newer AMDGPU instruction-definition style.
