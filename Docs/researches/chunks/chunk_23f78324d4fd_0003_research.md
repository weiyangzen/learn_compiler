# Chunk Research: chunk_23f78324d4fd_0003

Source: `sources/valgrind/VEX/priv/guest_ppc_toIR.c`  
Line range: 14413-20923

## Scope

This chunk starts in the tail of `dis_fp_pair_prefix` and ends inside the opening `cntlzdm` case of `dis_logical_mask_bits`. It covers several PowerPC guest-to-IR translator families:

- Floating-point pair, merge, move, and FPSCR instructions.
- Decimal floating point helper routines and DFP instruction translators.
- AltiVec/VSX data stream, processor control, element insert/extract, rotate, count, conversion, and vector arithmetic translators.
- The beginning of logical mask bit instructions, with the implementation continuing after the requested range.

Most functions translate a decoded PowerPC instruction into VEX IR by extracting instruction fields, validating forms and ISA availability, emitting disassembly text with `DIP`, creating IR temporaries, calling `assign`, and updating guest state through `put*` helpers.

## APIs And Entry Points

### Floating-Point Translators

- `dis_fp_pair(prefix, theInstr)` handles `lfdpx`, `stfdpx`, `lfdp`, and `stfdp`. It enforces even FPR pair starts, computes high and low effective addresses with `ea_rAor0_idxd` or `ea_rAor0_simm`, and loads/stores two adjacent FPRs.
- `dis_fp_merge(prefix, theInstr)` handles `fmrgew` and `fmrgow` by reinterpreting F64 registers as I64, extracting high or low 32-bit words, combining them with `Iop_32HLto64`, and writing an F64 result.
- `dis_fp_move(prefix, theInstr)` handles `fcpsgn`, `fneg`, `fmr`, `fnabs`, and `fabs`. `fcpsgn` manually combines the sign bit from `frA` with magnitude bits from `frB`; other cases map to simple F64 IR ops. If Rc is set, CR1 is cleared.
- `dis_fp_scr(prefix, theInstr, GX_level)` handles FPSCR moves and field mutations: `mtfsb1`, `mcrfs`, `mtfsb0`, `mtfsfi`, `mffs` variants, and `mtfsf`. It uses masked guest-state reads/writes and has GX-level handling for DFP/W-bit forms.

### DFP Helpers

The chunk defines DFP constants for long and extended formats, G/T field masks, exponent limits, digit counts, and temporary logical macros used only within the helper block.

Helper APIs include:

- `generate_store_DFP_FPRF_value(irType, src, vbi)` computes and stores the DFP FPRF classification for D128 values via the clean helper `generate_DFP_FPRF_value_helper`.
- `Gfield_encoding(lmexp, lmd32)` maps the left-most digit and leading exponent bits into the DFP G-field encoding.
- `Get_lmd(lmd, gfield_0_4)` decodes the left-most digit from G-field bits.
- `bcd_digit_inval(bcd_u, bcd_l)` returns an all-ones invalid mask if any BCD digit in a 60-bit string exceeds 9.
- `Generate_neg_sign_mask`, `Generate_pos_sign_mask`, `Generate_sign_bit`, and `Generate_inv_mask` validate and encode BCD sign nibbles.
- `Generate_132_bit_bcd_string(...)` expands DPD chunks from a D128 encoding into top/mid/low BCD chunks.
- `Count_zeros`, `Count_leading_zeros_60`, and `Count_leading_zeros_128` count leading zero decimal digits across BCD strings.
- `Check_unordered(val)` recognizes DFP NaN encodings from the G-field.

### DFP Translators

DFP instruction translation APIs in this chunk include:

- Arithmetic: `dis_dfp_arith`, `dis_dfp_arithq` for `dadd`, `dsub`, `dmul`, `ddiv` and quad forms.
- Logical shifts: `dis_dfp_shift`, `dis_dfp_shiftq` for left/right DFP shifts.
- Format conversion: `dis_dfp_fmt_conv`, `dis_dfp_fmt_convq` for D32/D64/D128 and integer conversion forms, including vector-I128 conversion forms `dcffixqq` and `dctfixqq`.
- Rounding: `dis_dfp_round`, `dis_dfp_roundq`.
- Quantize/significance rounding: `dis_dfp_quantize_sig_rrnd`, `dis_dfp_quantize_sig_rrndq`.
- Exponent extract/insert: `dis_dfp_extract_insert`, `dis_dfp_extract_insertq`.
- Comparison and tests: `dis_dfp_compare`, `dis_dfp_exponent_test`, `dis_dfp_class_test`, `dis_dfp_significant_digits`.
- BCD/DPD conversion: `dis_dfp_bcd`, `dis_dfp_bcdq`.

These translators rely heavily on DFP-specific IR ops such as `Iop_AddD64`, `Iop_AddD128`, `Iop_ExtractExpD64`, `Iop_InsertExpD128`, `Iop_DPBtoBCD`, `Iop_BCDtoDPB`, `Iop_QuantizeD64`, and `Iop_RoundD128toInt`.

### AltiVec And VSX Translators

- `dis_av_datastream(prefix, theInstr)` handles `dst`, `dstt`, `dstst`, `dststt`, `dss`, and `dssall`; these emit disassembly and validate reserved fields but do not generate memory-side effects.
- `dis_av_procctl(prefix, theInstr)` handles `mfvscr` and `mtvscr`, moving between vector registers and `PPC_GST_VSCR`.
- `dis_av_extend_sign_count_zero(prefix, theInstr, allow_isa_3_0)` handles LSB zero counts into a GPR, vector negation, parity, sign-extension forms, and ISA 3.0 vector count-trailing-zero forms.
- `dis_av_rotate(prefix, theInstr)` implements vector rotate-left-and-mask insert/AND forms for word and doubleword elements.
- `dis_av_insert_element(prefix, theInstr)` inserts bytes, halfwords, words, and doublewords from GPR or VSR/vector sources into vector registers using right-indexed helper semantics, with left-indexed forms converted by subtracting from the maximum byte index.
- `dis_av_extract_element(prefix, theInstr)` extracts unsigned byte/halfword/word elements from vector registers into GPRs.
- `dis_vx_conv(prefix, theInstr, opc2)` handles a large set of VSX scalar/vector conversion instructions between F64/F32, signed/unsigned integers, and VSR vector formats.
- `dis_vxv_dp_arith(prefix, theInstr, opc2)` handles vector double-precision VSX add/sub/mul/div/sqrt, fused multiply-add/sub variants, and vector software-test divide/sqrt instructions.
- `dis_vxv_sp_arith(prefix, theInstr, opc2)` handles vector single-precision add/sub/mul/div/sqrt, fused multiply-add/sub variants, and software-test divide/sqrt instructions.
- `dis_av_count_bitTranspose(prefix, theInstr, opc2)` handles vector count-leading-zero, population count by byte/halfword/word/doubleword, `vgbbd`, and `vbpermd`.
- `dis_logical_mask_bits(prefix, theInstr, vbi)` begins at the end of the chunk and handles scalar logical mask bit instructions. Only its setup and the beginning of the shared X-form group are visible here.

## Control Flow

Most translators follow the same control-flow pattern:

1. Decode instruction fields with `ifield*` and `IFIELD`.
2. Reject prefixed forms via `PREFIX_CHECK` or `vassert(!prefix_instruction(prefix))`.
3. Validate primary opcode and reserved bits.
4. Select instruction behavior with a `switch` over `opc1`, `opc2`, or an instruction subfield.
5. Emit IR by assigning temps and writing guest state.
6. Return `True` for translated forms and `False` for unrecognized or invalid forms.

Floating-point and DFP functions commonly set CR1 to zero for Rc forms because exception status is not modeled. DFP compare/test functions write both the requested CR field and FPCC. Several DFP class/test functions build masks from comparisons rather than using C control flow because the generated result must be an IR expression evaluated at guest runtime.

The DFP BCD paths have larger internal branches:

- Decode (`ddedpd`, `ddedpdq`) converts DPD to BCD and repacks unsigned or signed BCD strings depending on `sp`.
- Encode (`denbcd`, `denbcdq`) validates digits and signs, constructs DFP significands when valid, and substitutes a NaN-like invalid result when invalid.

VSX conversion has a two-stage structure. The first switch prepares typed source temps for classes of opcodes, then the second switch emits opcode-specific destination IR. Vector double/single arithmetic also groups opcode cases by shared arithmetic shape and chooses the exact IR op and operand ordering inside nested switches.

The visible tail begins with an incomplete previous function body: lines 14413-14440 finish a prefixed FP pair store path, including host-endian ordering of V128 halves. The visible range also ends inside `dis_logical_mask_bits`, after `cntlzdm` has started computing mask-derived intermediate values; the rest of that function is outside this chunk.

## State And Side Effects

Guest architectural state touched in this chunk includes:

- FPR/DFP registers through `getFReg`, `putFReg`, `getDReg`, `putDReg`, `getDReg32`, `putDReg32`, `getDReg_pair`, and `putDReg_pair`.
- Vector and VSX state through `getVReg`, `putVReg`, `getVSReg`, and `putVSReg`.
- GPRs through `getIReg` and `putIReg`.
- FPSCR/FPCC/C bits through `getGST_masked`, `getGST_masked_upper`, `putGST_masked`, `putGST_field`, `putC`, and `putFPCC`.
- CR fields through `putGST_field(PPC_GST_CR, ...)`, `putCR321`, and `putCR0`.
- VSCR through `getGST(PPC_GST_VSCR)` and `putGST(PPC_GST_VSCR, ...)`.
- Memory only in the FP pair load/store paths, using `load` and `store` at computed effective addresses.

The generated IR depends on global translation mode and host/guest settings:

- `mode64` selects 32-bit vs 64-bit address/register operations and affects population-count handling.
- `host_endness` controls ordering for the prefixed FP pair store fragment at the chunk start.
- `GX_level` enables DFP/FPSCR extended behaviors in `dis_fp_scr`.
- `allow_isa_3_0` gates ISA 3.0 vector count-trailing-zero instructions.
- `VexAbiInfo* vbi` is passed into helper-backed paths for clean helper calls and bit extraction/popcount helpers.

## Dependencies

This chunk depends on translator infrastructure defined elsewhere in the same file or VEX:

- Instruction field extractors: `ifieldOPC`, `ifieldRegDS`, `ifieldRegA`, `ifieldRegB`, `ifieldOPClo8`, `ifieldOPClo9`, `ifieldOPClo10`, `ifieldRegXT`, `ifieldRegXA`, `ifieldRegXB`, `ifieldBIT0`, `IFIELD`.
- IR construction helpers: `newTemp`, `assign`, `mkexpr`, `mkU8`, `mkU32`, `mkU64`, `binop`, `unop`, `triop`, `qop`, `load`, `store`, `IRExpr_ITE`.
- Register/state helpers: all `get*Reg`/`put*Reg` families, `getGST*`, `putGST*`, `putCR*`, `putFPCC`, `putC`.
- Address helpers: `ea_rAor0_idxd`, `ea_rAor0_simm`.
- Vector helpers: `breakV128to4x32`, `breakV128to4xF64`, `mkV128from32`, `mkOr4_V128`, `mkOr4_V128_expr`, `mkXOr4_32`, `extract_field_from_vector`, `insert_field_into_vector`.
- Floating-point helpers: `get_IR_roundingmode`, `get_IR_roundingmode_DFP`, `handle_SNaN_to_QNaN_32`, `is_NaN`, `getNegatedResult`, `getNegatedResult_32`, `do_fp_tsqrt`, `_do_fp_tdiv`.
- Bit and helper-call support: `gen_POPCOUNT`, `gen_vpopcntd_mode32`, `extract_bits_under_mask`, `popcnt64`, `fnptr_to_fnentry`, `mkIRExprCCall`.
- Diagnostics and assertions: `DIP`, `vex_printf`, `vassert`, `vpanic`.

The DFP FPRF helper calls the C helper `generate_DFP_FPRF_value_helper`, which is not defined in this chunk. The logical mask translator calls `extract_bits_under_mask` and `popcnt64`; their implementations and the rest of `dis_logical_mask_bits` are outside this range.

## Risks And Edge Cases

- The chunk begins and ends at function boundaries that are not clean: the first visible lines are a tail fragment of `dis_fp_pair_prefix`, and the final function is incomplete. Any merged report must reconcile those with adjacent chunks.
- DFP exception modeling is intentionally incomplete. Many comments state that inexact and hardware exception bits are not simulated; Rc forms often clear CR1 rather than reporting real exception state.
- `dis_dfp_arith`, `dis_dfp_arithq`, `dis_dfp_shift`, and `dis_dfp_shiftq` have switches without explicit default failure before writing the destination. They are likely called only after higher-level opcode dispatch has narrowed valid cases, but standalone misuse could write an uninitialized temp.
- DFP BCD encoding uses all-ones/all-zero masks to select between valid packed results and invalid encodings. These paths are dense and sensitive to nibble ordering, sign encodings, and left-vs-right indexing.
- Several vector element insertion cases compute adjusted indices but then pass `rA` directly in right-indexed variants after assigning `adj_index`. This may be intentional because the helper masks internally, but it is worth cross-checking with helper semantics.
- `dis_av_extend_sign_count_zero` writes the result of `vclzlsbb`/`vctzlsbb` through `putIReg(rT_addr, Iop_32Uto64(...))` without a visible 32-bit-mode alternative in this chunk.
- Some VSX single-precision operations note precision or backend limitations. `xvaddsp`, `xvmulsp`, and `xvsubsp` comments say the backend ignores rounding mode; `xvdivsp` and `xvsqrtsp` are emulated through F64 operations and truncation.
- Saturating conversion paths contain instruction-specific NaN/underflow/overflow precedence, including a comment that hardware behavior for `xvcvdpuxws` appears not to match the ISA.
- ISA gating is local and mixed: most functions only reject prefixed forms, while `vctz*` additionally require `mode64` and `allow_isa_3_0`.

## Unresolved Cross-Chunk References

- Lines 14413-14440 finish `dis_fp_pair_prefix`, whose signature, setup, and earlier cases are in the previous chunk.
- Higher-level dispatch that decides when these translator functions are called is outside this chunk. Some functions rely on that dispatch to avoid unsupported opcode cases.
- `generate_DFP_FPRF_value_helper`, `extract_bits_under_mask`, `popcnt64`, `gen_POPCOUNT`, `gen_vpopcntd_mode32`, vector field insertion/extraction helpers, and floating test helpers are outside this range.
- `dis_logical_mask_bits` starts at line 20871 but continues after line 20923. Only its setup and the beginning of the shared `cntlzdm`/`pextd`/`cfuged`/`cnttzdm` group are visible here.
- The higher-level ISA feature selection for DFP, VSX, and AltiVec translators is not visible in this chunk, except for local checks like `GX_level` and `allow_isa_3_0`.
