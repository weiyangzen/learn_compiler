# Chunk Research: chunk_2034571e9dba_0004

Source path: `sources/valgrind/VEX/priv/guest_ppc_toIR.c`
Line range: 20924-27344

## Scope

This chunk covers the middle of Valgrind VEX's PowerPC-to-IR translator. It begins inside the tail of `dis_logical_mask_bits`, then defines a sequence of Altivec/VSX decode helpers for logical mask-bit operations, floating-point comparisons, scalar and vector VSX arithmetic, miscellaneous VSX instructions, VSX loads/stores/moves, paired vector load/store, and quad-precision VSX operations. It ends inside `dis_vx_permute_misc`, after decoding only the first part of `xxpermdi`.

The code is not standalone. It relies on translator-wide helpers and state declared earlier in `guest_ppc_toIR.c`, including instruction field extractors, guest register accessors, IR construction helpers, floating-point classification helpers, effective-address helpers, and global translation state such as `mode64`, `host_endness`, and the current IRSB.

## APIs And Decoder Surface

- Tail of `dis_logical_mask_bits` handles scalar mask-bit instructions already entered before this chunk: `pextd`, `cfuged`, `cnttzdm`, and `pdepd`. It writes a GPR with `putIReg`.
- `dis_vector_logical_mask_bits(UInt prefix, UInt theInstr, UInt opc2, const VexAbiInfo* vbi)` decodes vector mask-bit operations:
  - `vgnb` gathers every Nth bit into a GPR, with range validation for `N` in 2..7.
  - `vcfuged`, `vpextd`, `vpdepd`, `vclzdm`, and `vctzdm` operate on the high and low 64-bit lanes independently and write a vector register with `putVReg`.
- `ppc_cmp_t` defines PPC comparison condition constants used by VSX vector FP compare helpers: equal, greater-than, greater-or-equal, and less-than.
- `get_fp_cmp_CR_val(IRExpr*)` maps VEX `Iop_CmpF64` condition encodings into PPC CR/FPCC condition bits.
- Floating-point max/min helpers `_get_maxmin_fp_NaN`, `_get_maxmin_fp_cmp`, and `get_max_min_fp` implement PPC special handling for signed zero, QNaN, and SNaN.
- `_get_vsx_rdpi_suffix` and `_do_vsx_fp_roundToInt` support VSX double-precision round-to-integer instruction families and choose the VEX rounding mode.
- `dis_vxv_misc` decodes miscellaneous vector VSX FP instructions, including reciprocal estimates, reciprocal-square-root estimates, vector max/min, copy-sign, abs/negative-abs/negate, and round-to-integer variants for SP/DP lanes.
- `dis_vxs_arith` decodes scalar VSX arithmetic: scalar SP/DP add, subtract, multiply, divide, sqrt, multiply-add/subtract and negative multiply-add/subtract variants, plus `xstdivdp` and `xstsqrtdp` test instructions that write CR fields.
- `dis_vx_cmp` handles scalar VSX DP compare to CR/FPCC for `xscmpudp` and `xscmpodp`.
- `do_vvec_fp_cmp` and `dis_vvec_cmp` implement vector VSX FP compare instructions for DP and SP, optionally recording aggregate all-true/all-false status into CR6.
- `dis_load_vector_special` handles `lxvkq`, mapping a restricted immediate to predefined quad-precision constants.
- `dis_vxs_misc` is a large scalar/misc VSX decoder. It covers exponent compare/extract/insert, word extract/insert, scalar DP abs/copy-sign/min/max/test-data-class, byte/halfword/word/doubleword reverse instructions, half-precision and bfloat16 conversions, splats, and vector test-data-class/insert-exponent variants.
- `dis_vx_misc` covers scalar DP compare-style operations and Type-C min/max instructions, handling NaN/SNaN result masking before writing `XT`.
- `dis_vx_logic` decodes VSR logical operations: `xxlxor`, `xxlor`, `xxlnor`, `xxland`, `xxlandc`, `xxlorc`, `xxlnand`, and `xxleqv`.
- `dis_vx_load` decodes indexed VSX loads and several byte/halfword/word/doubleword lane-loading forms, including `lxsiwzx`, `lxsiwax`, `lxvr*`, `lxvx`, `lxvl`, `lxvll`, `lxvwsx`, `lxsspx`, `lxsdx`, `lxsibzx`, `lxsihzx`, `lxvd2x`, `lxvdsx`, `lxvw4x`, `lxvh8x`, and `lxvb16x`.
- `dis_vx_move` handles `mfvsrld`, `mfvsrdd`, and `mtvsrws`-style VSR/GPR moves and splats.
- `dis_vsx_vector_paired_load_store` handles paired vector load/store `lxvpx` and `stxvpx`.
- `dis_vx_store` decodes indexed VSX stores: `stxsiwx`, `stxvx`, `stxvl`, `stxvll`, `stxsspx`, `stxsdx`, `stxsibx`, `stxsihx`, `stxvd2x`, `stxvw4x`, `stxvh8x`, and `stxvb16x`.
- `dis_vx_Scalar_Round_to_quad_integer` handles quad-precision round-to-integer instructions `xsrqpi`, `xsrqpix`, and `xsrqpxp`.
- `dis_vx_Floating_Point_Arithmetic_quad_precision` handles quad-precision arithmetic and conversion instructions such as `xsaddqp`, `xsmulqp`, `xsmaddqp`, `xsmsubqp`, negative FMA variants, `xssubqp`, `xsdivqp`, `xssqrtqp`, and several `xscv*` conversion forms.
- `dis_vx_scalar_quad_precision` handles quad-precision compare, copy-sign, compare-to-CR/FPCC, exponent compare, Type-C min/max, test data class, abs/negate/extract/insert exponent/significand operations.
- The chunk ends inside `dis_vx_permute_misc` after starting `xxsldwi` and `xxpermdi`; the rest of this decoder is outside the range.

## Control Flow

Most functions follow the same decode pattern:

1. Extract primary opcode, secondary opcode, register fields, immediates, and record bits with `ifield*`/`IFIELD`.
2. Reject prefixed encodings with `PREFIX_CHECK` or `vassert(!prefix_instruction(prefix))` where the instruction class has no prefixed form.
3. Validate the primary opcode, usually `0x3C` for VSX XX-form decoders or `0x1F`/`0x04` for indexed/vector forms.
4. Read source registers or memory into IR temporaries with `getVSReg`, `getVReg`, `getIReg`, `load`, and effective-address helpers.
5. Dispatch on `opc2` or subfields such as `inst_select`, `uim`, `R`, `RMC`, and record bits.
6. Build VEX IR expressions using arithmetic, comparison, vector-lane, conversion, rounding, classification, and bitwise IROps.
7. Commit results to guest state with `putVSReg`, `putVReg`, `putIReg`, `putGST_field`, `putFPCC`, `generate_store_FPRF`, or memory `store`.
8. Return `True` on handled instructions and `False` after printing a diagnostic for unrecognized opcodes or invalid subfields.

Several cases intentionally return early after writing CR/FPCC or FPRF side effects, for example scalar compare/test-data-class and half/quad conversion paths. Load/store paths branch heavily on `host_endness` to assemble architected PPC element order from host-endian memory operations. Length-based load/store operations derive byte counts from the high byte of `rB`, clamp or mask counts greater than 16, and preserve untouched memory/register bytes with explicit masks.

## State And Side Effects

- Guest VSR state is the dominant output. Most VSX arithmetic, logical, misc, load, move, and quad-precision functions write VSRs with `putVSReg`.
- Altivec vector register state is written by `dis_vector_logical_mask_bits` through `putVReg`; `vgnb` is a visible exception that writes a GPR.
- GPR state is read for effective addresses and move/load-length fields, and written by scalar mask-bit operations, `vgnb`, `mfvsrld`, and scalar extract-significand/exponent paths that target integer registers.
- Memory state is read by `dis_vx_load`, `dis_vsx_vector_paired_load_store`, and the read-modify-write parts of length stores; memory is written by `dis_vx_store` and `stxvpx`.
- CR and FPCC state are updated by scalar FP compares, compare-exponent instructions, test-data-class instructions, vector compare record forms, `xstdivdp`, `xstsqrtdp`, and many quad-precision compare/test paths.
- FPRF state is updated by selected conversions and arithmetic through `generate_store_FPRF`, especially half/quad conversion and quad arithmetic paths.
- Translation control state is not mutated directly, but error paths return `False` to signal that an instruction was not decoded.

## Key Dependencies

- IR construction helpers: `newTemp`, `assign`, `mkexpr`, `mkU8`, `mkU16`, `mkU32`, `mkU64`, `mkV128`, `unop`, `binop`, `triop`, `qop`, `IRExpr_ITE`, `load`, and `store`.
- Register and guest-state helpers: `getIReg`, `putIReg`, `getVReg`, `putVReg`, `getVSReg`, `putVSReg`, `putGST_field`, `putFPCC`, and `generate_store_FPRF`.
- Instruction field helpers: `ifieldOPC`, `ifieldOPClo10`, `ifieldOPClo9`, `ifieldRegA`, `ifieldRegB`, `ifieldRegDS`, `ifieldRegXT`, `ifieldRegXS`, `ifieldRegXTp`, `ifieldRegXA`, `ifieldRegXB`, `ifieldSHW`, `ifieldDM`, `ifieldBIT10`, and `IFIELD`.
- Addressing helpers and global mode: `ea_rAor0_idxd`, `ea_rAor0`, `mkSzOp`, `mkSzImm`, `mode64`, and `host_endness`.
- Floating-point helpers: `get_IR_roundingmode`, `set_round_to_Oddmode`, `is_NaN`, `is_sNaN`, `is_Inf`, `is_Zero`, `is_Denorm`, `create_DCM`, `do_fp_tdiv`, `do_fp_tsqrt`, `getNegatedResult`, `Quad_precision_gt`, and vector conversion helpers for half/bfloat16.
- Mask-bit helpers from earlier in the file: `extract_bits_under_mask`, `deposit_bits_under_mask`, `count_bits_under_mask`, and `popcnt64`.
- VEX IROps used here include scalar FP/quad FP arithmetic and conversion ops, vector lane extraction/packing ops, endian-reversal ops, `Perm8x16`, and bitwise/shift/compare operations across I8/I16/I32/I64/V128/F64/F128.
- Diagnostics and safety use `DIP`, `vex_printf`, `vassert`, and `vpanic`.

## Risks And Invariants

- Prefix handling is an invariant. Most functions in this chunk reject prefixed instructions, while a few bfloat16 conversion branches also explicitly require `!prefix`; mixing those conditions can cause wrong decoding for ISA 3.1-era forms.
- Primary opcode checks are part of decoder routing. A helper called with the wrong `opc1` returns `False`; dispatch tables outside this chunk must match these expectations.
- Endianness is high-risk in load/store code. Many cases manually split V128 values into 32-bit stores or reconstruct vectors from byte/halfword loads. `host_endness` determines lane order and whether post-load reversal or address adjustment is required.
- Length-based load/store semantics are subtle. `lxvl`, `lxvll`, `stxvl`, and `stxvll` clamp or mask the byte count from `rB >> 56`; they also preserve bytes outside the requested range. Off-by-one errors in masks or shifts would change architected memory state.
- Several instructions intentionally leave unused vector lanes undefined architecturally, but this implementation often writes zero or copies full vectors for convenience. Any later refactor must preserve the chosen defined IR behavior if tests depend on it.
- Floating-point exception flags are often not implemented. Comments explicitly note missing exception behavior for ordered/unordered compares, SNaN invalid operation, and Type-C quad min/max. The current IR prioritizes data result and CR/FPCC/FPRF updates where implemented.
- NaN/SNaN and signed-zero logic is hand-coded. The max/min and round-to-integer helpers rely on exact masks such as `0x0008000000000000`, `0x8000000000000000`, and exponent/significand masks.
- Quad-precision operations depend on VEX F128 IROps and classification helpers. If backend support is incomplete or platform-specific, these decoder paths may compile but fail at lowering.
- Some `DIP` strings appear inconsistent with comments or case names, for example move/store labels around `mfvsrdd`/`mtvsrws` and `stxvh8x`; these are diagnostic risks rather than core semantic risks unless tests compare disassembly output.
- `dis_vx_misc` has `trap_enabled` hardcoded to zero, so the SNaN trap-preserve path is effectively dormant in this chunk.
- The chunk begins and ends mid-function. Local syntax or control-flow analysis must account for braces and cases outside the requested line range.

## Unresolved Cross-Chunk References

- The first lines are the continuation of `dis_logical_mask_bits`; its function signature, primary opcode setup, and earlier `cntlzdm` path are in the previous chunk.
- `dis_vx_permute_misc` continues after line 27344. The completion of `xxpermdi`, later permute/select cases, default handling, and final return are unresolved here.
- Top-level dispatch into these helpers is outside this chunk, including ISA feature gating, how `opc2` is selected for each helper, and how `allow_isa_3_0` is passed.
- Definitions for core translator helpers and globals are outside this chunk: field extractors, register accessors, effective-address builders, IR helpers, FPRF/FPCC helpers, classification helpers, `PREFIX_CHECK`, `SIGN_BIT`, `SIGN_MASK`, and ABI-dependent helper calls.
- Correctness of half-precision, bfloat16, and F128 operations depends on VEX IROp semantics and backend lowering outside this source range.
- Memory exception behavior, alignment behavior, and PPC architectural traps are not resolved in this chunk; the visible code builds IR loads/stores but does not show the surrounding VEX memory fault model.
