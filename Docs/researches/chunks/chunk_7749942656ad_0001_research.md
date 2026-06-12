# Chunk Research: chunk_7749942656ad_0001

Source path: `sources/valgrind/VEX/priv/guest_mips_toIR.c`
Line range: 1-7689

## Scope

This chunk is the beginning of Valgrind VEX's MIPS-to-IR translator. It establishes the shared translation globals, register-offset maps, IR construction helpers, FPU/MSA state helpers, branch helpers, a subset of MIPS64 and Cavium instruction decoding, and the first large block of MSA instruction decoders. The chunk ends inside `msa_3R_10`, so the function and the MSA 3R decode family continue in later chunks.

## APIs and Entry Points Visible in This Chunk

- Global translator state:
  - `host_endness`, `guest_code`, `guest_PC_curr_instr`, `irsb`, `mode64`, `fp_mode64`, `fp_mode64_fre`, and `has_msa`.
  - These are configured by the outer translator entry path outside this chunk and then read by almost every helper here.
- Guest-state offset APIs:
  - `integerGuestRegOffset(UInt iregNo)` maps GPRs 0-31 to `VexGuestMIPS32State` or `VexGuestMIPS64State` offsets.
  - `floatGuestRegOffset(UInt fregNo)` maps FP registers 0-31 to MIPS32/MIPS64 guest-state offsets.
  - `accumulatorGuestRegOffset(UInt acNo)` maps MIPS32 DSP accumulator registers `guest_ac0` through `guest_ac3`.
  - `msaGuestRegOffset(UInt msaRegNo)` maps MSA vector registers `guest_w0` through `guest_w31`.
- Guest-state read/write helpers:
  - `getIReg`, `putIReg`, `getHI`, `putHI`, `getLO`, `putLO`, `getFCSR`, `putFCSR`, `getLLaddr`, `putLLaddr`, `getLLdata`, `putLLdata`, `getMSACSR`, `putMSACSR`, `getULR`.
  - `getFReg`, `putFReg`, `getDReg`, and `putDReg` implement FPU register access across 32-bit, 64-bit, FRE, and MSA-aliasing modes.
  - `getWReg` and `putWReg` access MSA `V128` registers; `putWReg` also mirrors the low 64 bits into the corresponding FP register.
  - Non-static helpers exported to other parts of this translation file or included helper code include `getAcc`, `getDSPControl`, `getIReg`, `putIReg`, `mkNarrowTo32`, `putLO`, and `putHI`.
- IR construction helpers:
  - Bit packing macros `BITS2` through `BITS8`.
  - Load/store address macros including `LOAD_STORE_PATTERN`, `LOAD_STORE_PATTERN_MSA`, `LOADX_STORE_PATTERN`, and unaligned-load helper patterns.
  - Common ALU/shift macros such as `SXXV_PATTERN`, `SXX_PATTERN`, `ALU_PATTERN`, and 64-bit variants.
  - Width helpers `mkNarrowTo8`, `mkNarrowTo16`, `mkNarrowTo32`, `mkWidenFrom32`, `narrowTo`, `mkSzImm`, `mkSzConst`, `mkSzAddr`, and `mkSzOp`.
  - Floating reinterpretation helpers `getLoFromF64`, `getHiFromF64`, and `mkWidenFromF32`.
- Control-flow helpers:
  - `branch_or_jump`, `is_Branch_or_Jump_and_Link`, and `branch_or_link_likely` classify raw instruction words from `guest_code`.
  - `jmp_lit32`, `jmp_lit64`, `putPC`, `mips_next_insn_if`, `dis_branch_likely`, `dis_branch`, and `dis_branch_compact` generate PC updates and `IRStmt_Exit` control flow.
  - `dis_instr_branch` handles a subset of MIPS64 regimm branches.
- Instruction decoder helpers visible in this range:
  - `dis_instr_shrt` handles MIPS64 doubleword shifts and rotates.
  - `dis_instr_CCondFmt` handles FPU compare instructions `C.cond.S` and `C.cond.D`.
  - `dis_instr_CVM` handles Cavium OCTEON-specific instructions, indexed loads, and atomics.
  - MSA decoder blocks include `msa_I8_logical`, `msa_I8_branch`, `msa_I8_shift`, `msa_I5_06`, `msa_I5_07`, `msa_BIT_09`, `msa_BIT_0A`, `msa_3R_0D`, `msa_3R_0E`, `msa_3R_0F`, and the beginning of `msa_3R_10`.

## Control Flow

- The chunk mostly defines helper routines called by later top-level decode functions. The top-level dispatcher `disInstr_MIPS` and most opcode-family dispatchers are not in this chunk.
- Raw instruction fetch uses `getUInt`, which builds a 32-bit instruction word from `guest_code` according to compile-time `_MIPSEL` or `_MIPSEB`.
- Branch classification helpers decode opcode, `rt`, function, and coprocessor format fields via macros from `mips_defs.h`/`guest_mips_defs.h`. These helpers identify normal branches, jumps, link branches, likely branches, FPU branches, MSA branches, R6 FPU branches, DSP `bposge32`, and Cavium bit branches.
- Branch IR generation has two styles:
  - Delay-slot-aware branches create an `IRStmt_Exit` through an out-parameter and let surrounding translation handle sequencing.
  - Compact branches stop the block immediately, set `dres->whatNext`, emit guarded exits, and write the fall-through PC.
- FPU compare decoding maps VEX floating compare results into MIPS FCSR condition bits. It builds intermediate MIPS condition masks and then uses `setFPUCondCode`.
- Cavium atomics use a load, construct a new value, emit `IRStmt_CAS`, and then call `jump_back` with `Ijk_Yield` if the compare-and-swap failed. This models retry/yield behavior at the current PC.
- MSA decoders are table-like nested switches:
  - Each function extracts an operation group, data format (`df`), source vector `wt`, or immediate fields from `cins`.
  - Each decoded case emits a `DIP` disassembly string, allocates VEX temporaries, reads `w` registers, builds vector IR operations, and writes `wd`.
  - Unsupported operation/format combinations return `-1`; successful decodes return `0`.

## State and Side Effects

- GPR zero is special-cased in `getIReg` and `putIReg`: reads return literal zero and writes to register 0 are ignored.
- `putLO` and `putHI` update both architectural LO/HI and MIPS32 DSP accumulator 0 halves, preserving compatibility between regular MIPS32 multiply/divide state and DSP accumulator state.
- `calculateFCSR` and `calculateMSACSR` call dirty helpers:
  - `mips_dirtyhelper_calculate_FCSR_fp64`
  - `mips_dirtyhelper_calculate_FCSR_fp32`
  - `mips_dirtyhelper_calculate_MSACSR`
  They explicitly declare guest-state reads through `IRDirty::fxState` and then write the returned CSR value.
- FPU state is mode-sensitive:
  - `fp_mode64` changes FP register type between `F32` and `F64`.
  - `fp_mode64_fre` causes writes to odd/even neighboring FP slots to maintain FRE register aliasing behavior.
  - `has_msa` causes FP writes to mirror into MSA vector registers when FP64 mode is active.
- MSA state is represented as `Ity_V128`, but `putWReg` also writes the corresponding FP register from the low 64 bits. This creates a deliberate alias between MSA and FP state.
- `get_IR_roundingmode` and `get_IR_roundingmode_MSA` translate MIPS two-bit rounding modes from `FCSR`/`MSACSR` into VEX IR rounding-mode encoding.
- Load/store and atomic helpers choose address/data widths from `mode64` and memory endianness from `_MIPSEL`/`_MIPSEB`.

## Dependencies

- VEX IR APIs and types from `libvex_ir.h`, including `IRSB`, `IRExpr`, `IRTemp`, `IRStmt`, `IRDirty`, `IRCAS`, `IROp`, `IRConst`, `IRJumpKind`, and helper constructors such as `binop`, `unop`, `mkU32`, `mkU64`, `newTemp`, `assign`, `stmt`, `load`, and `mkIRCAS`.
- Guest-state layouts from `libvex_guest_mips32.h` and `libvex_guest_mips64.h`.
- Decode-field and sign-extension helpers from `guest_mips_defs.h` and `mips_defs.h`, including `get_opcode`, `get_rs`, `get_rt`, `get_rd`, `get_sa`, `get_function`, `get_fmt`, `get_FC`, `get_fs`, `get_ft`, `get_cond`, `get_imm`, `get_code`, `get_msb`, `get_lsb`, `extend_s_*`, and `toUInt`.
- Generic VEX translation infrastructure from `guest_generic_bb_to_IR.h`, `main_util.h`, and `main_globals.h`, including `DIP`, `vassert`, `vpanic`, `vex_printf`, `vex_bzero`, and IR environment access through `irsb->tyenv`.
- Dirty helper functions declared elsewhere:
  - `mips_dirtyhelper_calculate_FCSR_fp64`
  - `mips_dirtyhelper_calculate_FCSR_fp32`
  - `mips_dirtyhelper_calculate_MSACSR`
- Later chunks depend on the helper APIs defined here for all remaining MIPS and MSA decoding.

## Notable Instruction Coverage in This Chunk

- MIPS64 shifts/rotates: `DSRL`, `DROTR`, `DSRL32`, `DROTR32`, `DSRLV`, `DROTRV`, `DSLL`, `DSLL32`, `DSLLV`, `DSRA`, `DSRA32`, `DSRAV`.
- FPU compare: `C.cond.S` and `C.cond.D`, with all 16 condition codes.
- Branch subset: `BLTZ`, `BGEZ`, `BGEZAL`, and `BLTZAL` in `dis_instr_branch`, plus general branch classification helpers.
- Cavium OCTEON/OCTEON2:
  - Atomic add/increment/decrement/set/clear/swap word and doubleword forms.
  - `DMUL`, `BADDU`, `POP`, `DPOP`, `CINS`, `CINS32`, `EXTS`, `EXTS32`, `SNE`, `SEQ`, `SEQI`, `SNEI`.
  - Indexed loads `LWX`, `LHX`, `LDX`, `LBUX`, `LWUX`, `LHUX`, `LBX`.
- MSA immediate/vector blocks:
  - I8 logical and bit-select forms: `ANDI.B`, `ORI.B`, `NORI.B`, `XORI.B`, `BMNZI.B`, `BMZI.B`, `BSELI.B`, `SHF.B/H/W`.
  - I5/I10 immediate arithmetic/compare/load forms: `ADDVI`, `SUBVI`, `MAXI_S/U`, `MINI_S/U`, `CEQI`, `CLTI_S/U`, `CLEI_S/U`, `LDI`.
  - BIT immediate forms: shifts, bit clear/set/negate, bit insert left/right, signed/unsigned saturation, rounded arithmetic/logical shifts.
  - 3R vector forms: shifts, bit operations, insert operations, vector add/sub/min/max/absolute min/max, compare equal/less-than/less-or-equal, and the beginning of absolute add/saturating add/average operations.

## Risks and Edge Cases

- The global translator state makes helper correctness dependent on proper setup by the outer dispatcher. Incorrect `mode64`, `fp_mode64`, `fp_mode64_fre`, `has_msa`, or `guest_PC_curr_instr` setup would silently change emitted IR.
- Many offset functions are large manual switch tables over guest-state fields. They are straightforward but high-maintenance if guest-state layouts change.
- `calculateFCSR` and `calculateMSACSR` rely on accurate `fxState` declarations. Missing or undersized state ranges could affect optimization or correctness around dirty helper calls. The MSA helper marks each vector register read as `sizeof(ULong)` even though MSA registers are `V128`, which is worth validating against VEX dirty-helper conventions.
- The FPU/MSA aliasing behavior in `putFReg`, `putDReg`, and `putWReg` is subtle and endianness-sensitive. FRE odd/even register mirroring and MSA vector mirroring are likely regression-prone.
- Branch helpers mix 32-bit and 64-bit address arithmetic. `mkSzAddr` sign-extends 32-bit addresses for 32-bit mode, so callers must pass intended MIPS effective targets rather than raw host-sized values.
- `jump_back` always emits an `IRConst_U64` target even though `OFFB_PC` may refer to a 32-bit PC field in MIPS32 builds. The Cavium atomic helpers appear mostly 64-bit-oriented, but this deserves cross-checking with callers and build targets.
- Several MSA implementations synthesize constants by shifting replicated immediates into `ULong`. Signed-immediate cases often depend on C cast behavior such as `char stemp = ((int)tmp << 27) >> 27`; portability and compiler assumptions matter.
- Some vector average/saturation expressions are hand-expanded rather than using one VEX op. These are sensitive to lane width and rounding semantics, especially around signed values and maximum negative values.
- The chunk contains no direct tests or validation hooks; correctness is inferred from generated IR patterns and later execution.

## Unresolved Cross-Chunk References

- The outer dispatcher that sets `host_endness`, `guest_code`, `guest_PC_curr_instr`, `irsb`, `mode64`, `fp_mode64`, `fp_mode64_fre`, and `has_msa` is outside this chunk.
- The main MIPS decode functions that call `dis_instr_shrt`, `dis_instr_CCondFmt`, `dis_instr_branch`, `dis_instr_CVM`, and the MSA helpers are outside this chunk.
- `disMSAInstr_MIPS_WRK` and the mapping from MSA opcode fields to `msa_I8_*`, `msa_I5_*`, `msa_BIT_*`, and `msa_3R_*` helpers are outside this chunk.
- `msa_3R_10` starts at line 7001 but is incomplete at line 7689. This chunk covers `ADD_A`, `ADDS_A`, `ADDS_S`, `ADDS_U`, `AVE_S`, `AVE_U`, `AVER_S`, and the beginning of `AVER_U`; the rest of `AVER_U` and the function return/closing logic continue in the next chunk.
- The remaining MSA 3R groups (`msa_3R_11` onward), MSA element/vector/2R/2RF/load/store decoders, and top-level MIPS opcode-family decoders are in later chunks.
- Dirty helper implementations and declarations for MIPS FCSR/MSACSR calculations are outside this file range.
- The guest-state struct definitions and field aliasing contracts for FP/MSA/DSP registers are in included headers, not visible here.
