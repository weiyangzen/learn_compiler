# Chunk Research: chunk_4aaea022fbab_0003

Source path: `sources/valgrind/VEX/priv/guest_arm64_toIR.c`
Line range: 13858-16582

## Scope

This chunk is the final slice of the ARM64 guest-to-VEX-IR translator. It starts in the middle of `dis_AdvSIMD_two_reg_misc`, continues through the complete fp16 AdvSIMD two-register misc decoder, vector-by-indexed-element and crypto/FP helper decoders, the SIMD/FP dispatcher, the single-instruction worker, and the public `disInstr_ARM64` entry point.

The code is executable decoder logic. It matches ARM64 instruction bitfields, emits VEX IR with helper constructors such as `assign`, `binop`, `triop`, `qop`, `stmt`, and `IRStmt_Dirty`, updates architectural guest state through register/flag/PC writers, and returns `True` only when an instruction encoding was accepted.

The requested range ends at the end of the file. The beginning is not a function boundary: lines before 13858 contain the earlier cases and prologue for `dis_AdvSIMD_two_reg_misc`.

## APIs And Functions Covered

- `dis_AdvSIMD_two_reg_misc` tail, beginning mid-function at line 13858: handles vector ABS/NEG, floating compare against zero, vector FABS/FNEG, narrowing and saturating narrowing, SHLL, vector FP narrow/long conversions, FRINT variants, vector FP-to-int conversions, reciprocal estimate, integer-to-FP vector conversion, floating reciprocal/rsqrt estimate, and vector FSQRT.
- `dis_AdvSIMD_two_reg_misc_fp16`: decodes fp16 vector FABS/FNEG, FSQRT, and FCMxx against zero when `VEX_HWCAPS_ARM64_FP16` is present.
- `dis_AdvSIMD_vector_x_indexed_elem`: decodes vector-by-element FMLA/FMLS, FMUL/FMULX, MLA/MLS/MUL, widening multiply-accumulate/subtract, saturating doubling multiply/accumulate/subtract, SQDMULH/SQRDMULH, and SQRDMLAH/SQRDMLSH.
- `dis_AdvSIMD_crypto_aes`, `dis_AdvSIMD_crypto_three_reg_sha`, `dis_AdvSIMD_crypto_two_reg_sha`, `dis_AdvSIMD_crypto_three_reg_sha512`, and `dis_AdvSIMD_crypto_two_reg_sha512`: decode AES, SHA1, SHA256, and SHA512 AdvSIMD crypto instructions, using dirty helpers for cryptographic transforms.
- `dis_AdvSIMD_fp_compare`, `dis_AdvSIMD_fp_conditional_compare`, and `dis_AdvSIMD_fp_conditional_select`: decode scalar FP compare, conditional compare, and conditional select instructions, including NZCV flag updates.
- `dis_AdvSIMD_fp_data_proc_1_source`, `dis_AdvSIMD_fp_data_proc_2_source`, and `dis_AdvSIMD_fp_data_proc_3_source`: decode scalar FP unary, binary, and fused ternary operations.
- `dis_AdvSIMD_fp_immediate`: decodes scalar `FMOV` immediate for S/D registers.
- `dis_AdvSIMD_fp_to_from_fixedp_conv` and `dis_AdvSIMD_fp_to_from_int_conv`: decode scalar FP/fixed-point/integer conversion and general-register FP move instructions.
- `dis_AdvSIMD_dot_product`: decodes vector and by-element `SDOT`/`UDOT`.
- `dis_ARM64_simd_and_fp`: dispatches the SIMD/FP top-level group to all specialized decoders in fixed order.
- `disInstr_ARM64_WRK`: initializes `DisResult`, fetches one 32-bit instruction, handles Valgrind special preambles, and dispatches top-level ARM64 instruction groups.
- `disInstr_ARM64`: public ARM64 instruction disassembler entry point; initializes translator globals, calls the worker, advances PC on success, and converts decode failures into `Ijk_NoDecode`.

## Control Flow

Most decoder functions have the same shape: define an `INSN` bit-slice macro, reject nonmatching fixed opcode fields, extract instruction fields into local `UInt`s, then test specific encodings with `if` or `switch` blocks. On a match, they emit IR, print a disassembly with `DIP`, return `True`, and stop. If no case matches, they return `False` and let the next decoder try the same instruction.

The tail of `dis_AdvSIMD_two_reg_misc` is mostly sequential pattern matching on `bitU`, `size`, and `opcode`. Several instruction families compute a small `ix` selector to normalize multiple encodings into one switch: FP comparisons against zero, FRINT, and FCVT vector conversions. Illegal lane arrangements such as non-Q 1D vector forms are rejected with `return False`.

`dis_AdvSIMD_vector_x_indexed_elem` additionally derives element indexes from `H`, `L`, and `M` bits. It rejects impossible byte/double indexed variants, duplicates the selected vector element with `math_DUP_VEC_ELEM`, and then emits vector operations over the duplicated lane.

Crypto decoders split vector registers into high/low 64-bit values and call dirty helpers via `unsafeIRDirty_1_N`. Several cases mask unused input halves before helper calls so Memcheck does not treat architecturally ignored bits as undefined-value uses.

Scalar FP compare/conditional compare convert VEX floating compare results to ARM64 NZCV with `mk_convert_IRCmpF64Result_to_NZCV`; conditional compare chooses between real compare flags and the immediate `nzcv` using `IRExpr_ITE` on `mk_arm64g_calculate_condition(cond)`.

`dis_ARM64_simd_and_fp` is a linear dispatcher. Earlier decoders shadow later ones if they accept an instruction, so decode order is part of the API. `disInstr_ARM64_WRK` is the top-level worker: it first recognizes Valgrind special 20-byte instruction sequences, then dispatches by `insn[28:25]` to data-processing, branch/system, load/store, register, or SIMD/FP decoders. `disInstr_ARM64` wraps this by setting globals and final PC/no-decode behavior.

## State And Data Effects

- Vector and FP register state is read through `getQReg128`, `getQRegLO`, `getQRegHI64`, and `getQRegLane`, and written through `putQReg128`, `putQRegLO`, `putQRegHI64`, `putQRegLane`, and `putLO64andZUorPutHI64`.
- Integer register state is read/written with `getIRegOrZR`, `getIReg32orZR`, `getIReg64orZR`, `putIRegOrZR`, `putIReg32orZR`, and `putIReg64orZR`.
- Narrow vector forms consistently zero or preserve upper halves according to AdvSIMD rules through `math_MAYBE_ZERO_HI64`, `math_MAYBE_ZERO_HI64_fromE`, `mkVecZEROHIxxOFV128`, and explicit `putQRegLane(dd, 1, mkU64(0))`.
- Saturating vector instructions update the FPSR QC flag through `updateQCFLAGwithDifference` or `updateQCFLAGwithDifferenceZHI` by comparing saturated and unsaturated results.
- FP rounding-sensitive operations depend on `mk_get_IR_rounding_mode()` or explicit `IRRoundingMode` constants such as `Irrm_ZERO`, `Irrm_PosINF`, `Irrm_NegINF`, `Irrm_NEAREST`, and `Irrm_NEAREST_TIE_AWAY_0`.
- Compare and conditional compare instructions update ARM64 flags via `setFlags_COPY`; normal FP/vector arithmetic does not alter flags.
- `disInstr_ARM64_WRK` and `disInstr_ARM64` update PC with `putPC`. Success with `Dis_Continue` advances by 4 or 20 bytes; special stop cases set `Ijk_ClientReq`, `Ijk_NoRedir`, or `Ijk_InvalICache`; failed decodes set PC back to the current instruction and return `Ijk_NoDecode`.
- `disInstr_ARM64` stores translation-wide globals: `irsb`, `host_endness`, and `guest_PC_curr_instr`.

## Dependencies

- VEX IR constructors and statement helpers: `newTemp`, `newTempV128`, `assign`, `mkexpr`, `unop`, `binop`, `triop`, `qop`, `mkU8`, `mkU32`, `mkU64`, `mkV128`, `stmt`, `IRStmt_Dirty`, and `unsafeIRDirty_1_N`.
- ARM64 register and flag helpers defined elsewhere in this file: Q/I register accessors, `putPC`, `setFlags_COPY`, `mk_arm64g_calculate_condition`, `nameQReg128`, `nameQRegLO`, `nameIRegOrZR`, `nameArr_Q_SZ`, and `nameCC`.
- Vector math helper layer: `mkVec*` opcode selectors, `math_MAYBE_ZERO_HI64`, `math_ADDLP`, `math_BINARY_WIDENING_V128`, `math_MULL_ACC`, `math_SQDMULL_ACC`, `math_SQDMULH`, `math_SQRDMLAH`, `math_WIDEN_LO_OR_HI_LANES`, lane concatenation helpers, and duplication helpers.
- IR floating/integer conversion and arithmetic primops such as `Iop_F32toF16`, `Iop_F64toF32`, `Iop_RoundF32toInt`, `Iop_F32toI32S`, `Iop_I64UtoF64`, `Iop_MAddF64`, `Iop_CmpF16`, and many vector comparison/arithmetic ops.
- Hardware capability data from `VexArchInfo`, especially `VEX_HWCAPS_ARM64_FP16` for fp16 scalar/vector decodes.
- Dirty helper functions for AES/SHA operations: `arm64g_dirtyhelper_AESE`, `AESD`, `AESMC`, `AESIMC`, `SHA1*`, `SHA256*`, and `SHA512*`.
- External Valgrind/VEX runtime concepts: `DisResult`, `Dis_Continue`, `Dis_StopHere`, `Ijk_*` jump kinds, `vex_inject_ir`, `OFFB_NRADDR`, `OFFB_CMSTART`, `OFFB_CMLEN`, `getUIntLittleEndianly`, and `vex_printf`.

## Risks And Invariants

- Decode order matters in `dis_ARM64_simd_and_fp`; moving a decoder can change which function claims overlapping encodings.
- Many cases return `False` for architecturally unallocated encodings. Treating those as assertions or silently accepting them would change SIGILL/no-decode behavior.
- The non-Q vector forms must zero the upper 64 bits. Several implementations rely on helper wrappers rather than explicit lane writes, so changing helper semantics has broad architectural impact.
- Saturating instructions depend on comparing the right saturated and nonsaturated intermediate values. Incorrect `opZHI` handling can set QC based on architecturally inactive high lanes.
- Several comments admit semantic approximations: `FCVTXN` uses `Irrm_NEAREST` though ARM says round-to-odd; vector/scalar `FRINTX` exact-exception behavior is uncertain or incomplete; scalar `FMAXNM`/`FMINNM` are mapped to non-NM max/min helpers; `FMULX` is treated like `FMUL`; vector FMLA/FMLS by element notes double rounding instead of fused FMA. These are known fidelity risks.
- FP compare functions intentionally ignore the exception distinction between signaling and quiet NaNs for `FCMP`/`FCMPE` and `FCCMP`/`FCCMPE`.
- Dirty crypto helpers are opaque side-effect boundaries from this chunk's perspective. Argument ordering and masking are critical for both correctness and undefined-value diagnostics.
- Special-instruction preamble handling reads five 32-bit words from `guest_instr`; callers must provide enough accessible bytes for the 20-byte special sequence probe.
- `disInstr_ARM64` assumes ARM64 fixed-width, 4-aligned instructions and asserts `guest_PC_curr_instr` alignment.
- Failed subdecoders are expected not to mutate `dres`; `disInstr_ARM64_WRK` asserts that invariant after a top-level decode failure.

## Unresolved Cross-Chunk References

- The prologue and earlier cases of `dis_AdvSIMD_two_reg_misc` are before line 13858. This chunk cannot independently describe all encodings accepted by that function.
- Helper implementations for register access, vector math construction, rounding mode extraction, QC flag update, NZCV conversion, condition evaluation, and naming are outside this range.
- Definitions and precise side effects of all `arm64g_dirtyhelper_*` crypto helpers are outside this chunk.
- Earlier SIMD/FP decoders called by `dis_ARM64_simd_and_fp` are outside this chunk; whole-group decode coverage and ordering effects require those earlier chunks.
- Non-SIMD top-level decoders called by `disInstr_ARM64_WRK` are outside this chunk: data-processing immediate, branch/system, load/store, and data-processing register.
- The file-level globals referenced here, including `irsb`, `host_endness`, and `guest_PC_curr_instr`, are defined earlier in the file.
