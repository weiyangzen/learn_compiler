# Chunk Research: chunk_bd0add7e8cc1_0001

Source path: `sources/valgrind/VEX/priv/guest_arm_toIR.c`
Line range: 1-7297

## Scope

This chunk is the opening 7,297 lines of Valgrind VEX's ARM guest-to-IR translator. It contains file licensing and translator notes, global per-instruction translation state, low-level ARM/Thumb decode helpers, guest-state register accessors, condition-code and APSR helpers, ARM shifter/effective-address helpers, and the first large block of NEON data-processing decoders.

The chunk is not a complete translation unit by itself. It ends inside `dis_neon_data_2reg_misc`, specifically in the `VUZP` branch after the completed `VSWP` and `VTRN` cases. Later chunks must contain the remainder of two-register miscellaneous NEON decoding, the higher-level ARM/Thumb instruction dispatchers, block translation entry points, and any test-only code near the file tail.

## APIs And Local Helpers

- Global translator state:
  - `host_endness` controls VFP single-register lane offset decisions.
  - `guest_R15_curr_instr_notENC` tracks the decoded guest address for PC-relative semantics and side exits.
  - `__curr_is_Thumb` gates ARM-only versus Thumb-only helper use.
  - `irsb` is the current IR superblock receiving generated statements.
  - `r15written`, `r15guard`, and `r15kind` record implicit ARM writes to `r15` so the enclosing decoder can emit a branch after translating an instruction.
- Debug and assertion macros:
  - `DIP` and `DIS` emit trace disassembly when `VEX_TRACE_FE` is enabled.
  - `ASSERT_IS_THUMB` and `ASSERT_IS_ARM` enforce mode-specific helper usage.
- Decode and bit utilities:
  - `getUIntLittleEndianly`, `getUShortLittleEndianly`, `ROR32`, `popcount32`, `setbit32`.
  - `BITS2` through `BITS12` and `SLICE_UInt` assemble and extract instruction fields.
- IR construction helpers:
  - `mkU64`, `mkU32`, `mkU8`, `mkU128`, `mkexpr`, `unop`, `binop`, `triop`, `loadLE`, `storeLE`, `storeGuardedLE`, `loadGuardedLE`, `stmt`, `assign`, `newTemp`, `align4if`, and `genROR32`.
  - `get_FAKE_roundingmode` supplies `Irrm_NEAREST` for vector floating-point primops that require an IR rounding-mode argument.
- Guest register accessors:
  - Integer registers: `integerGuestRegOffset`, `llGetIReg`, `getIRegA`, `getIRegT`, `llPutIReg`, `putIRegA`, `putIRegT`, `isBadRegT`.
  - NEON/VFP registers: `doubleGuestRegOffset`, `llGetDReg`, `getDReg`, `llPutDReg`, `putDReg`, `llGetDRegI64`, `getDRegI64`, `llPutDRegI64`, `putDRegI64`, `quadGuestRegOffset`, `llGetQReg`, `getQReg`, `llPutQReg`, `putQReg`, `floatGuestRegOffset`, `llGetFReg`, `llGetFReg_up_to_64`, `llPutFReg`, `llPutFReg_up_to_64`, `putFReg`.
  - Misc state: `putMiscReg32`, `get_ITSTATE`, `put_ITSTATE`, `get_QFLAG32`, `put_QFLAG32`, `or_into_QFLAG32`, `put_GEFLAG32`, `get_GEFLAG32`, GE flag fanout helpers, `mk_get_IR_rounding_mode`.
- Condition and flag APIs:
  - `name_ARMCondcode`/`nCC` for trace names.
  - `mk_armg_calculate_condition_dyn`, `mk_armg_calculate_condition`, `mk_armg_calculate_flag_c`, `mk_armg_calculate_flag_v`, `mk_armg_calculate_flags_nzcv`, and `mk_armg_calculate_flag_qc` wrap helper calls from `guest_arm_defs.h`.
  - `setFlag_QC`, `setFlags_D1_D2_ND`, `setFlags_D1_D2`, `setFlags_D1_ND`, and `setFlags_D1` update lazy condition-code thunks or sticky QC state.
  - `synthesise_APSR` and `desynthesise_APSR` bridge between architectural APSR bits and VEX's split NZCV/Q/GE representation.
- Side-exit and illegal-instruction helpers:
  - `mk_skip_over_A32_if_cond_is_false`, `mk_skip_over_T16_if_cond_is_false`, `mk_skip_over_T32_if_cond_is_false`.
  - `gen_SIGILL_T_if_nonzero`, `gen_SIGILL_T_if_in_but_NLI_ITBlock`, `gen_SIGILL_T_if_in_ITBlock`.
- Arithmetic and addressing helpers:
  - `armUnsignedSatQ`, `armSignedSatQ`, signed overflow predicates for add/sub, shift-result/carry helpers for LSL/LSR/ASR/ROR by immediate or register, `mk_shifter_operand`, and ARM effective-address builders for immediate and register offsets.
  - `mk_convert_IRCmpF64Result_to_NZCV`, `thumbExpandImm`, `thumbExpandImm_from_I0_I1`, `compute_ITSTATE`, `gen_BITREV`, `gen_REV`, and `gen_REV16`.
- NEON decoders visible in this chunk:
  - Register-number extraction: `get_neon_d_regno`, `get_neon_n_regno`, `get_neon_m_regno`.
  - Small families: `dis_neon_vext`, `binop_w_fake_RM`, `dis_neon_vtb`, `dis_neon_vdup`.
  - Large families: `dis_neon_data_3same`, `dis_neon_data_3diff`, `dis_neon_data_2reg_and_scalar`, `dis_neon_data_2reg_and_shift`, and the beginning of `dis_neon_data_2reg_misc`.

## Control Flow

Translation helpers append VEX IR to the current global `irsb` via `stmt` and `assign`. Most helpers are expression builders with assertions on instruction mode, register ranges, IR types, and legal instruction encodings. A `False` return from a decoder means "not this encoding" or "undefined/unimplemented encoding"; several NEON decoders explicitly allow dead temporary assignments on failed paths because later IR optimization removes them.

Register reads follow ARM architectural PC semantics:

1. Raw `llGetIReg(15)` reads `guest_R15T`.
2. ARM-mode `getIRegA(15)` returns `guest_R15_curr_instr_notENC + 8`.
3. Thumb-mode `getIRegT(15)` returns `guest_R15_curr_instr_notENC + 4`.

Integer ARM writes to `r15` flow through `putIRegA`. The helper writes the register conditionally or unconditionally and records `r15written`, `r15guard`, and `r15kind`; the enclosing ARM decoder outside this chunk is expected to turn that recorded write into a branch. Thumb `putIRegT` rejects writes to `r15` in this helper path.

Condition handling is lazy. Arithmetic decoders set `guest_CC_OP`, `guest_CC_DEP1`, `guest_CC_DEP2`, and `guest_CC_NDEP`; later condition checks call `armg_calculate_condition` or flag-specific helpers. Conditional updates use `IRExpr_ITE` or guarded memory statements with `guardT`, where `IRTemp_INVALID` means unconditional.

Thumb IT handling maintains a non-ARM-ARM internal `guest_ITSTATE` shift-register encoding. The SIGILL helpers temporarily back out `ITSTATE` before generating precise illegal-instruction exits, then restore the new value for fall-through IR.

NEON decoding follows ARM ARM categories:

- `dis_neon_vext`, `dis_neon_vtb`, and `dis_neon_vdup` decode special vector extract/table/duplicate forms.
- `dis_neon_data_3same` is a large switch on `A`, `B`, `C`, `U`, `Q`, and element `size`, covering same-width vector arithmetic, logical, compare, shift-by-vector, min/max, absolute-difference, multiply, pairwise, and vector floating-point operations.
- `dis_neon_data_3diff` handles widening, narrowing, absolute-difference-long, multiply-long, and saturating doubling multiply-long forms, generally converting D-register inputs to Q-register results.
- `dis_neon_data_2reg_and_scalar` matches scalar-lane multiply and multiply-accumulate encodings using `INSN` field extraction and lane duplication.
- `dis_neon_data_2reg_and_shift` decodes immediate shift, rounding shift, shift-accumulate, insert, saturating shift, narrowing, widening, and fixed/floating conversion forms.
- `dis_neon_data_2reg_misc` begins by decoding reverse, pairwise-add-long, count/negate/absolute/compare-with-zero, swap, and transpose forms. The function is incomplete in this chunk.

## State And Data Effects

- Generated IR mutates `VexGuestARMState` fields through `IRStmt_Put`, including general registers, VFP/NEON D/Q storage, `guest_FPSCR`, `guest_ITSTATE`, `guest_QFLAG32`, `guest_GEFLAG*`, and lazy CC fields.
- Memory helper effects are explicit little-endian loads/stores. Guarded loads and stores are expressed as `IRStmt_LoadG` and `IRStmt_StoreG`; unconditional guarded-load fast paths manually select load width and extension.
- Saturating integer and NEON operations set sticky Q/QC state through `or_into_QFLAG32`, `setFlag_QC`, or direct FPSCR updates. QC detection often compares saturating results to unsaturated results, or checks special minimum-value multiply cases.
- GE flags are stored as four separate zero-or-nonzero fields rather than a packed APSR nibble. Synthesis and desynthesis pack/unpack bits 16-19.
- NEON operations write D or Q registers through `putDRegI64`/`putQReg`, respecting `condT` for Thumb IT conditional execution. Some instructions such as `VBSL`, `VBIT`, `VBIF`, `VPADAL`, multiply-accumulate, shift-accumulate, `VSWP`, and `VTRN` read the old destination before writing it.
- Floating-point vector operations use VEX floating-point primops, sometimes with fake nearest rounding, and do not model all FPSCR rounding modes in this visible chunk.
- Trace output is side-effect-free with respect to translated guest semantics but depends on `vex_traceflags`.

## Dependencies

- VEX public and private headers:
  - `libvex_basictypes.h`, `libvex_ir.h`, `libvex.h`, `libvex_guest_arm.h`.
  - `main_util.h`, `main_globals.h`, `guest_generic_bb_to_IR.h`, `guest_arm_defs.h`.
- Guest state layout:
  - `VexGuestARMState` field offsets from `libvex_guest_arm.h` are hard-coded through `offsetof` macros. Any layout or type change must remain consistent with `IRExpr_Get`/`IRStmt_Put` types used here.
- IR APIs and opcodes:
  - Constructors such as `IRExpr_Const`, `IRExpr_Load`, `IRStmt_WrTmp`, `IRStmt_Put`, `IRStmt_Exit`, `IRExpr_ITE`, `IRStmt_LoadG`, `IRStmt_StoreG`, `mkIRExprCCall`, and many `Iop_*` scalar/vector primops.
- ARM helper calls:
  - `armg_calculate_condition`, `armg_calculate_flag_c`, `armg_calculate_flag_v`, `armg_calculate_flags_nzcv`, and `armg_calculate_flag_qc` are external helper functions declared through ARM guest definitions.
- Runtime/global services:
  - `vassert`, `vpanic`, `vex_printf`, `vex_sprintf`, `ppIROp`, `addStmtToIRSB`, `newIRTemp`, `typeOfIRExpr`, `typeOfIRTemp`, `isPlausibleIRType`, and `toUInt`.
- Later code outside this chunk must call these helpers from actual ARM, Thumb, and NEON top-level dispatchers and must consume the recorded `r15written` state.

## Risks And Invariants

- Mode invariants are critical. ARM helpers assume ARM PC bias and 4-byte alignment; Thumb helpers assume Thumb PC bias, low-bit encoded continuation addresses, and ITSTATE handling.
- `r15written` supports only one implicit PC write per instruction path. `putIRegA` asserts no competing `r15` update has already been recorded.
- Lazy CC helpers require `ARMG_CC_OP_*` values to fit in the low 4 bits because condition and operation are packed into one helper argument.
- Shifter carry outputs must be zero in bits 31:1. Comments state that both IR optimizations and slow-path flag helpers depend on this.
- Some helpers read old flags or guest registers and are explicitly unsafe after writes to guest state for the same instruction. Decoders must compute such operands before emitting architectural `PUT`s.
- `floatGuestRegOffset` only supports little-endian host behavior; the big-endian branch asserts. The file comments also call out VFP endianness as not fully thought through.
- `setFlags_D1_D2_ND` appears to call `typeOfIRTemp(irsb->tyenv, t_dep1 == Ity_I32)` rather than comparing `typeOfIRTemp(..., t_dep1)` to `Ity_I32`; this is visible chunk-local risk unless it is masked by macro typing or historical build behavior.
- Several VFP/NEON paths use fake nearest rounding, so exact FPSCR rounding-mode behavior is not uniformly modeled in this chunk.
- Immediate shift/narrowing code has edge cases where `shift_imm == 0` interacts with `mkU8(shift_imm - 1)` in rounding paths. Some branches special-case zero, but not every nearby path is obviously guarded by local inspection.
- Many NEON legality checks return `False` for invalid register pairing, unsupported `size`, or undefined encodings. Since some temporaries may already have been assigned, callers must treat a false decode as failed and rely on IR cleanup for abandoned temporaries.
- Saturating/QC logic is hand-built from comparisons, masks, and unsaturated equivalents. Bugs here would silently corrupt FPSCR/Q flag behavior while leaving vector result values apparently correct.
- The report range ends inside `dis_neon_data_2reg_misc`, so no whole-function control-flow guarantee can be made for that decoder from this chunk alone.

## Unresolved Cross-Chunk References

- The completion of `dis_neon_data_2reg_misc` starts after line 7297. The `VUZP` case is opened at this boundary and its writes, remaining cases, and final return behavior are outside this chunk.
- Top-level ARM and Thumb instruction translation functions that initialize globals, call these helpers, advance ITSTATE, handle `r15written`, and return `DisResult` are outside this chunk.
- NEON immediate, load/store, element, and dispatcher functions are outside this chunk; this range only covers several data-processing subdecoders.
- The implementation of ARM helper functions in `guest_arm_helpers.c` or related files is required to validate lazy CC/QC semantics.
- Tests or validation harnesses referenced in comments near the bottom of the file are outside the requested range.
- File-level limitations in the opening comment mention Thumb SVC ITSTATE correctness, VFP Thumb load/store ITSTATE rollback, and exception semantics for multi-register transfers; the relevant instruction bodies are not visible in this chunk.
