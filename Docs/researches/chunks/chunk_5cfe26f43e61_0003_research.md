# Chunk Research: chunk_5cfe26f43e61_0003

Source: `sources/valgrind/VEX/priv/guest_mips_toIR.c`
Line range: 14322-21108

## Scope and Boundary Context

This chunk starts in the middle of `msa_ELM` and ends in the middle of `disInstr_MIPS_WRK_10`. The visible code covers the tail of MIPS MSA element copy/insert handling, MSA vector/2R/2RF/load/store dispatch, the MSA top-level dispatcher, most of the core SPECIAL/SPECIAL2/SPECIAL3 integer decoders, the primary opcode group `disInstr_MIPS_WRK_00`, and the beginning of COP1/FPU/MSA branch handling in `disInstr_MIPS_WRK_10`.

The chunk depends heavily on helper APIs and macros defined earlier in the file, including `getIReg`, `putIReg`, `getWReg`, `putWReg`, `getFReg`, `putFReg`, `getDReg`, `putDReg`, `getHI`, `putHI`, `getLO`, `putLO`, `newTemp`, `assign`, `stmt`, `load`, `store`, `DIP`, `ILLEGAL_INSTRUCTON`, `LOAD_STORE_PATTERN`, `LOAD_STORE_PATTERN_MSA`, `ALU_PATTERN`, `ALUI_PATTERN`, `SXX_PATTERN`, `dis_branch`, `dis_branch_likely`, `dis_branch_compact`, `dis_instr_branch`, `calculateFCSR`, `calculateMSACSR`, and the IR construction helpers.

## APIs and Functions

### Tail of `msa_ELM`

The visible tail handles MSA element transfer instructions:

- `COPY_U.B/H/W` extracts byte, halfword, or word lanes from an MSA vector register and zero-extends into a GPR. It uses explicit lane extraction through nested `Iop_V128to64`, `Iop_V128HIto64`, `Iop_64to32`, `Iop_64HIto32`, `Iop_32to16`, `Iop_32HIto16`, `Iop_16to8`, and `Iop_16HIto8`.
- `COPY_S.D` and `INSERT.D` are legal only in `mode64`; otherwise they return `-2`.
- `INSERT.B/H/W/D` writes a scalar GPR value into a selected vector lane. For byte/half/word, it splits the destination vector into two 64-bit halves, constructs a shifted lane mask, clears the old lane, ORs in the new lane value, and reassembles with `Iop_64HLtoV128`.
- `INSVE.B/H/W/D` inserts lane 0 of source vector `ws` into selected lane `n` of destination vector `wd`. It materializes every lane into temporary scalars, substitutes one lane, and reconstructs the full V128 value.

### `msa_VEC(UInt cins, UChar wd, UChar ws)`

Decodes MSA VEC operations selected by `(cins & 0x03E00000) >> 21`, with `wt` from bits 20:16. It implements:

- `AND.V`, `OR.V`, `NOR.V`, `XOR.V`.
- `BMNZ.V`, `BMZ.V`, `BSEL.V`, each blending `wd`, `ws`, and `wt` with bitwise masks.

All successful paths write `wd` and return `0`; unknown operations return `-1`.

### `msa_2R(UInt cins, UChar wd, UChar ws)`

Decodes MSA two-register integer/vector operations. It asserts the 2R encoding bit with `vassert((cins & 0x00200000) == 0)`, extracts `operation`, `df`, and selects scalar type from `mode64`.

Implemented operations:

- `FILL.B/H/W/D`: splats a GPR scalar element into all vector lanes. `FILL.D` requires `mode64`; otherwise returns `-2`.
- `PCNT.B/H/W/D`: per-lane population counts. Byte count uses `Iop_Cnt8x16`; wider counts sum byte counts with masks and shifts.
- `NLOC.B/H/W/D`: count leading ones. Byte/half/word use `Iop_Cls*`; doubleword is implemented as `NotV128` then `Clz64x2`.
- `NLZC.B/H/W/D`: count leading zeroes with `Iop_Clz*`.

### `msa_2RF(UInt cins, UChar wd, UChar ws)`

Decodes MSA two-register floating-point operations. It extracts `operation`, `df`, and also aliases `wt` from bits 20:16 for CSR calculation calls.

Implemented operations:

- `FCLASS.W/D`: classifies FP lanes into MSA class bitmasks using exponent, sign, quiet/signaling NaN bit, and fraction masks.
- `FTRUNC_S.W/D`, `FTRUNC_U.W/D`: truncate FP to signed/unsigned integer lanes with round-to-zero and update MSACSR.
- `FSQRT.W/D`, `FRSQRT.W/D`, `FRCP.W/D`: square root and reciprocal estimate operations, using MSA rounding where applicable.
- `FRINT.W/D`: rounds FP lanes to integral FP values while preserving large finite values and handling NaNs specially.
- `FLOG2.W/D`: log2 operations.
- `FEXUPL.W/D`, `FEXUPR.W/D`: widen upper/lower half lanes from half/single to wider FP formats.
- `FFQL.W/D`, `FFQR.W/D`: fixed-point fractional conversion from left/right half lanes to FP with scaling division.
- `FTINT_S.W/D`, `FTINT_U.W/D`: FP to integer conversion using current MSA rounding mode.
- `FFINT_S.W/D`, `FFINT_U.W/D`: integer to FP conversion.

Most cases call `calculateMSACSR` before producing the vector result.

### `msa_MI10_load` and `msa_MI10_store`

Decode MSA MI10 vector loads/stores:

- `LD.B/H/W/D` and `ST.B/H/W/D`.
- Immediate `i10` is scaled by element width before address calculation.
- Little-endian builds load/store the V128 value directly.
- Big-endian builds reverse bytes within 16/32/64-bit lanes for H/W/D forms via `Iop_Reverse8sIn16_x8`, `Iop_Reverse8sIn32_x4`, and `Iop_Reverse8sIn64_x2`.

### `disMSAInstr_MIPS_WRK(UInt cins)`

Top-level MSA instruction dispatcher. It asserts `has_msa` and opcode prefix `0x78000000`, derives `minor_opcode`, `wd`, and `ws`, then dispatches to MSA helper families:

- I8, I5, BIT, 3R, ELM helpers from earlier chunks.
- `minor_opcode == 0x1E` selects `msa_VEC`, `msa_2R`, or `msa_2RF` based on encoding bits.
- `minor_opcode == 0x20` and `0x24` dispatch MI10 load/store.

Returns propagated helper status (`0`, `-1`, or `-2`).

### `disInstr_MIPS_WRK_Special`

Decodes opcode SPECIAL instructions by `function`. It handles:

- 32-bit shifts and rotates: `SLL`, `SRL/ROTR`, `SRA`, `SLLV`, `SRLV/ROTRV`, `SRAV`.
- MIPS R6 address-generation instructions: `LSA`, `DLSA`.
- Control transfer: `JR`, `JALR`, `SYSCALL`, `BREAK`, `SYNC`.
- Conditional moves: `MOVCI`, `MOVZ`, `MOVN`.
- HI/LO transfer and count operations: `MFHI`, `MTHI`, `MFLO`, `MTLO`, with DSP delegation and R6 `CLZ/CLO/DCLZ/DCLO` encodings.
- Multiply/divide families: `MULT/MULTU`, R6 `MUL/MUH/MULU/MUHU`, `DIV/DIVU/MOD/MODU`, MIPS64 `DMULT/DMULTU/DDIV/DDIVU`, and R6 `DMUL/DMUH/DMULU/DMUHU/DMOD/DMODU`.
- Arithmetic/logical/comparison: `ADD`, `ADDU`, `SUB`, `SUBU`, `AND`, `OR`, `XOR`, `NOR`, `SLT`, `SLTU`, `DADD`, `DADDU`, `DSUB`, `DSUBU`.
- Trap-on-compare: `TGE`, `TGEU`, `TLT`, `TLTU`, `TEQ`, `TNE`, mapping special trap codes 6 and 7 to `Ijk_SigFPE_IntOvf` and `Ijk_SigFPE_IntDiv`, otherwise `Ijk_SigTRAP`.
- R6 conditional zero selects: `SELEQZ`, `SELNEZ`.
- Doubleword shift encodings are delegated to `dis_instr_shrt(cins)`.

Overflowing integer add/sub emits `IRStmt_Exit` to `guest_PC_curr_instr + 4` with `OFFB_PC`.

### `disInstr_MIPS_WRK_Special2`

Decodes SPECIAL2 instructions:

- Cavium-specific encodings are delegated to `dis_instr_CVM` only when `VEX_MIPS_COMP_ID(...) == VEX_PRID_COMP_CAVIUM`.
- `MUL`, `MADD`, `MADDU`, `MSUB`, `MSUBU`, including HI/LO accumulation and DSP delegation for accumulator numbers 1-3 where applicable.
- Netlogic-specific `dmul`, `ldaddw`, `ldaddd`, `swapw`, `swapd`.
- Count operations `CLZ`, `CLO`, `DCLZ`, `DCLO`.

### `disInstr_MIPS_WRK_Special3`

Decodes SPECIAL3 instructions:

- MIPS64r2 bitfield extraction/insertion: `DEXTM`, `DEXTU`, `DINSM`, `DINSU`, `DINS`, `DEXT`.
- Word bitfield operations: `INS`, `EXT`.
- Byte/halfword shuffle operations: `DBSHFL` subcases `DSBH`, `DSHD`, R6 `DALIGN`, R6 `DBITSWAP`; `BSHFL` subcases R6 `BITSWAP`, `WSBH`, `SEB`, `SEH`, R6 `ALIGN`.
- `RDHWR`, including direct `ULR` read for hardware register 29 and dirty helper `mips_dirtyhelper_rdhwr` for supported registers.
- DSP and DSP2 encodings are delegated to `disDSPInstr_MIPS_WRK` when feature flags allow them.
- MIPS R6 `PREF` is ignored.
- Load-linked/store-conditional forms: `LL`, `SC`, `LLD`, `SCD`. These maintain LL state through `putLLaddr`, `putLLdata`, `getLLaddr`, `getLLdata`, invalidate `LLaddr` before CAS, and set the result GPR to success/failure.

### `disInstr_MIPS_WRK_00`

Decodes primary opcode group `opcode & 0x0F`:

- `0x00`: delegates SPECIAL.
- `0x01`: REGIMM group including `BLTZ/BGEZ`, likely forms, link forms, R6 `DAHI/DATI`, immediate traps `TGEI/TGEIU/TLTI/TLTIU/TEQI/TNEI`, DSP `BPOSGE32`, and ignored `SYNCI`.
- `J`, `JAL`.
- `BEQ/B`, `BNE`.
- `BLEZ` plus R6 compact branches `BLEZALC/BGEZALC/BGEUC`.
- `BGTZ` plus R6 compact branches `BGTZALC/BLTZALC/BLTUC`.
- Host-compile-time split for opcode `0x08`: pre-R6 `ADDI` or R6 compact branch group `BEQZALC/BEQC/BOVC`.
- `ADDIU`, `SLTI`, `SLTIU`, `ANDI`, `ORI`, `XORI`, `LUI`, and R6 `AUI`.

Branch paths use `dis_branch`, `dis_branch_likely`, `dis_branch_compact`, or `dis_instr_branch` depending on mode and encoding.

### Beginning of `disInstr_MIPS_WRK_10`

The visible part begins COP1/FP decoding:

- COP1 high-word moves `MFHC1` and `MTHC1`, gated by MIPS32R2 or R6.
- FPU condition-code branches `BC1T`, `BC1F`, `BC1TL`, `BC1FL`.
- MSA vector branch aliases under COP1 encoding: `BNZ.B/H/W/D`, `BNZ.V`, `BZ.B/H/W/D`, `BZ.V`.
- R6 `BC1EQZ` and `BC1NEZ`.
- Start of R6 floating comparison result instructions for double and single formats, `cmp.cond.d` and `cmp.cond.s`. The visible comparison cases build all-ones or zero FP bit patterns in `fd`, call `calculateFCSR`, and reject unsupported comparisons on non-R6.

The function continues past the chunk boundary.

## Control Flow

The dominant pattern is nested decode switches:

- MSA helpers switch on operation fields and data format (`df`), returning `-1` for unknown encodings and `-2` for illegal but recognized instructions.
- Top-level MSA dispatch selects helper families by `minor_opcode`.
- SPECIAL, SPECIAL2, SPECIAL3, and primary opcode decoders switch on function/opcode fields, frequently delegating extension-specific instructions to DSP or Cavium decoders.
- Branch and jump instructions either set `*lastn` directly for the next PC or call branch helpers that populate `bstmt`/`dres`.
- Traps and exceptions are represented as `IRStmt_Exit` or jump helpers with `Ijk_*` jump kinds.
- LL/SC paths use a guarded `mips_next_insn_if` fast-failure branch before emitting CAS.

Feature gating is pervasive. `VEX_MIPS_CPU_HAS_MIPSR6`, `VEX_MIPS_CPU_HAS_MIPS32R2`, `VEX_MIPS_PROC_DSP`, `VEX_MIPS_PROC_DSP2`, `has_msa`, component IDs, `mode64`, `fp_mode64`, and compile-time endian/ISA macros all affect the decoded operation or legality.

## State and Side Effects

The chunk writes several architectural state areas:

- GPRs through `putIReg`, with `mode64` determining sign/zero extension and truncation behavior.
- MSA vector registers through `putWReg`.
- FPU scalar/double registers through `putFReg`/`putDReg`.
- HI/LO through `putHI`/`putLO`.
- FCSR and MSACSR indirectly through `calculateFCSR` and `calculateMSACSR`.
- LL/SC reservation state through `putLLaddr` and `putLLdata`.
- PC/dispatcher state through `*lastn`, `putPC`, `dres->jk_StopHere`, `dres->whatNext`, and branch helper calls.
- Memory through vector loads/stores, Netlogic atomic-like load-add/swap instructions, and LL/SC CAS.

Most local IR state is temporary SSA-like IR (`IRTemp`) built with `newTemp`, `assign`, and expression constructors. The decoders assume helper macros keep MIPS register zero semantics and address calculations consistent.

## Dependencies

Key dependencies visible or implied in this chunk:

- VEX IR operators for scalar, vector, FP, memory, CAS, dirty helpers, and control-flow exits.
- Earlier helper definitions for register access, sign/zero extension, rounding mode selection, CSR updates, branch construction, and MIPS field extraction.
- Later top-level dispatch that calls `disInstr_MIPS_WRK_00` and `disInstr_MIPS_WRK_10`.
- External DSP decoder `disDSPInstr_MIPS_WRK`.
- Cavium and Netlogic extension helpers/encodings.
- Architecture feature bits in `VexArchInfo->hwcaps`.
- Global translator flags/state such as `mode64`, `fp_mode64`, `has_msa`, `guest_PC_curr_instr`, `MIPS_IEND`, `LLADDR_INVALID`, and guest-state offsets like `OFFB_PC`.

## Risks and Oddities

- The chunk begins mid-`msa_ELM`, so legality checks for lane indices and surrounding decode fields are not fully visible here.
- Several `DIP` strings appear inconsistent with comments or operands, for example `FILL.D` prints `FILL.W`, some `INSVE.H/W/D` comments mention `r%d[0]` while the source is a vector register, `NLZC.B` prints `NLZC.W`, `DSUBU` prints `dsub`, and `SCD` prints `sdc`.
- `FRINT.W/D` and several `msa_2RF` cases call `calculateMSACSR(ws, wt, ...)` even though this is a two-register instruction; `wt` is extracted from the same bits as `df`/source-related fields and may be intentional for exception bookkeeping, but it is a cross-check point.
- Integer overflow detection for `SUB`/`DSUB` uses multiplication by `-1` rather than a direct negation/sub expression. This can be harder to audit for edge cases such as minimum signed values.
- R6 opcode `0x08` in `disInstr_MIPS_WRK_00` is selected by host compile-time `__mips_isa_rev` macros, not only guest `archinfo->hwcaps`; this may make translation behavior depend on build host configuration.
- `mode64` paths often perform 32-bit operations and then sign-extend or zero-extend. Correctness depends on consistent use of `mkWidenFrom32`, `mkNarrowTo32`, and the selected signedness flag.
- MSA load/store endianness is compile-time selected by `_MIPSEL`/`_MIPSEB`; if VEX is cross-built or supports guest endianness independent of host defines, this pattern needs broader review elsewhere.
- LL/SC invalidates the reservation before CAS and uses `mips_next_insn_if` on address mismatch. Correctness depends on the helper’s control-flow semantics and on CAS old-value comparison matching guest LL data width.
- Many extension paths return `-2` for unsupported legal encodings and `-1` for decode failures; callers must preserve the distinction.
- `RDHWR` uses an unsafe dirty helper for selected registers, so helper purity, side effects, and guest-visible state must match VEX dirty-call expectations.

## Unresolved Cross-Chunk References

- Full `msa_ELM` setup, extraction of `df`, `n`, and surrounding validation is before this chunk.
- Definitions of helper macros and functions used throughout are before this chunk.
- The rest of `disInstr_MIPS_WRK_10` after `cmp.cond.s` continues beyond line 21108 and is needed to complete COP1/FPU behavior.
- The main top-level `disInstr_MIPS_WRK` dispatcher that invokes these group decoders is later in the file.
- DSP and Cavium behavior is delegated out of this visible code and requires other sections/files for full semantics.
