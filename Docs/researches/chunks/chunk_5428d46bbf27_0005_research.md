# Chunk Research: chunk_5428d46bbf27_0005

Source path: `sources/valgrind/VEX/priv/guest_ppc_toIR.c`  
Line range: 27345-33915

## Scope

This chunk contains the tail of VSX permute/misc decoding, then a large set of PowerPC AltiVec/Vector/VSX translation helpers. The code maps decoded PPC opcodes to VEX IR for vector loads/stores, integer arithmetic, quadword operations, logical operations, comparisons, multiply-sum, polynomial multiply, shifts, permutes, absolute difference, decimal/BCD operations, AES/SHA helpers, vector byte-mask operations, floating-point vector arithmetic/compare/convert, transactional memory stubs, and the beginning of a VSX opcode lookup table.

## APIs And Entry Points

- `dis_av_load(vbi, prefix, theInstr)` decodes AltiVec X-form vector loads: `lvsl`, `lvsr`, `lvebx`, `lvehx`, `lvewx`, `lvx`, and `lvxl`.
- `dis_av_store(prefix, theInstr)` decodes AltiVec X-form vector stores: `stvebx`, `stvehx`, `stvewx`, `stvx`, and `stvxl`.
- `dis_av_arith(prefix, theInstr)` handles many VX-form integer vector arithmetic instructions: add/subtract modulo and saturating variants, min/max/average, byte/halfword/word/doubleword multiply forms, vector divide/modulo, extended divide, and partial sum instructions.
- `dis_vx_quadword_arith(prefix, theInstr)` handles 128-bit integer vector operations: quadword rotate/shift, signed/unsigned compare, divide/modulo, mask rotate, add/subtract extended modulo/carry, and `vbpermq`.
- `dis_av_logic(prefix, theInstr)` maps vector boolean ops: `vand`, `vandc`, `vor`, `vxor`, `vnor`, `vorc`, `vnand`, `veqv`.
- `dis_av_cmp(prefix, theInstr)` handles integer vector comparisons, including equal, not equal, not equal or zero, signed/unsigned greater-than, and CR6 update for dot-form instructions.
- `dis_av_multarith(prefix, theInstr)` handles VA-form multiply-add and multiply-sum instructions including `vmhaddshs`, `vmhraddshs`, `vmladduhm`, `vmsumudm`, and byte/halfword multiply-sum variants.
- `dis_av_polymultarith(prefix, theInstr)` maps polynomial multiply-sum byte/halfword/word/doubleword ops to polynomial VEX IROps.
- `dis_av_shift(prefix, theInstr)` handles vector rotates, shifts, arithmetic shifts, octet shifts, and VN-form `vsldbi`/`vsrdbi`.
- `dis_av_permute(prefix, theInstr)` covers `vsel`, `vperm`, `vpermxor`, `vpermr`, `vsldoi`, merge, extract/insert, splat, and even/odd word merge operations.
- `dis_abs_diff(prefix, theInstr)` implements unsigned absolute difference for byte/halfword/word lanes.
- `dis_av_mult10(prefix, theInstr)` handles 128-bit decimal-style multiply-by-10 and carry/extended forms.
- `dis_av_pack(prefix, theInstr)` handles pack, saturating pack, pixel pack/unpack, and sign-extension unpack instructions.
- `dis_av_cipher(prefix, theInstr)` maps AES-style vector cipher instructions to VEX cipher IROps.
- `dis_av_hash(prefix, theInstr)` maps SHA sigma word/doubleword instructions to `Iop_SHA256`/`Iop_SHA512`.
- `_get_quad_modulo_or_carry(vecA, vecB, cin, modulo)` is a local helper for 128-bit add/subtract modulo/carry built from four 32-bit steps.
- `copy_MSB_bit_fields(src, size, vbi)` extracts MSBs from vector elements into a GPR mask using `extract_bits_under_mask`.
- `dis_VSR_byte_mask(prefix, theInstr, vbi)` handles mask expand/extract, GPR-to-mask vector construction, and count-mask-bit instructions.
- `bcd_sign_code_adjust(ps, tmp)` adjusts BCD sign nibbles after BCD add/sub when `ps` changes the expected sign code.
- `dis_av_bcd_misc(prefix, theInstr, vbi)` handles `bcdcpsgn.` and sets CR6 from BCD sign/zero/validity.
- `dis_av_bcd(prefix, theInstr, vbi)` handles BCD add/sub, decimal shifts/truncation, BCD/zoned/national conversions, and CR6 construction.
- `dis_av_fp_arith(prefix, theInstr)` handles AltiVec single-precision vector FP arithmetic and estimates.
- `dis_av_fp_cmp(prefix, theInstr)` handles FP vector comparisons and optional CR6 updates.
- `dis_av_fp_convert(prefix, theInstr)` handles fixed-point/FP conversions and FP rounding instructions.
- `dis_transactional_memory(prefix, theInstr, nextInstr, vbi, dres)` stubs PPC transactional memory decoding.
- `struct vsx_insn` and `vsx_xx2[]` begin a sorted VSX opcode-name lookup table; the table continues beyond this chunk.

## Control Flow

Most decoders follow the same pattern:

1. Extract instruction fields with helpers such as `ifieldOPC`, `ifieldRegDS`, `ifieldRegA`, `ifieldRegB`, `ifieldRegC`, `IFIELD`, `ifieldOPClo10`, and `ifieldOPClo11`.
2. Reject prefixed encodings via `PREFIX_CHECK`; comments state these instruction groups have no prefixed version.
3. Validate the primary opcode, usually `opc1 == 0x4` for AltiVec/Vector VX/VA forms or `opc1 == 0x1F` for load/store X-form.
4. Load guest vector/GPR inputs into VEX temporaries with `getVReg`, `getVSReg`, and `getIReg`.
5. Dispatch on secondary opcode bits with one or more `switch` statements.
6. Build VEX IR expressions using `unop`, `binop`, `triop`, `qop`, local helper expressions, and occasional clean/dirty helper calls.
7. Commit results with `putVReg`, `putVSReg`, `putIReg`, `store`, or CR helpers such as `putGST_field`, `putCR321`, and `set_AV_CR6`.
8. Return `True` for recognized translations and `False` after diagnostic `vex_printf` for unrecognized encodings.

Several functions have two-stage dispatch. `dis_vx_quadword_arith` first checks a 6-bit opcode for VA-form `vmsumcud`, then falls through to 11-bit VX-form cases, and then to 6-bit extended add/sub cases. `dis_av_permute`, `dis_av_pack`, and `dis_av_fp_arith` first try special VA-form or full-opcode groups, then apply extra operand constraints such as `vA_addr == 0` or `UIMM_5 == 0` before handling unary forms.

## State And Side Effects

- Vector register state is the main target. Most cases write `vD`, `vT`, or `vRT` via `putVReg`; the opening VSX cases write `putVSReg`.
- GPR state is affected by VSR byte-mask extract/count instructions through `putIReg`.
- Memory state is affected by vector load/store translation. Loads read aligned or element-aligned memory with `load`; stores write bytes/halfwords/words/vectors with `store`.
- `lvsl` and `lvsr` use dirty helpers (`ppc32g_dirtyhelper_LVS` or `ppc64g_dirtyhelper_LVS`) and explicitly declare guest vector-register write effects in `IRDirty.fxState`.
- Condition register state is modified by comparison dot forms, BCD instructions, quadword compare dot forms, and transactional-memory `tbegin.`. CR6 is updated by `set_AV_CR6` or `putGST_field(PPC_GST_CR, ..., 6)`, and quadword ordered compares can write an arbitrary CR field.
- Transactional memory is modeled by always failing `tbegin.`: it sets CR0, generates a TM reason, and calls `storeTMfailure(guest_CIA_curr_instr, tm_reason, guest_CIA_curr_instr + 4)`. Other TM instructions in this chunk are no-ops after decoding.
- The chunk uses many temporary IR values (`IRTemp`) to avoid direct scalar/vector manipulation and to expose lane operations to the VEX optimizer/backend.

## Dependencies

This chunk depends on earlier/later file-local infrastructure:

- Decode helpers and global state: `IFIELD`, `ifield*` accessors, `mode64`, `host_endness`, `guest_CIA_curr_instr`, `PREFIX_CHECK`, `DIP`, `vex_printf`, `vassert`.
- Guest state helpers: `getVReg`, `putVReg`, `getVSReg`, `putVSReg`, `getIReg`, `putIReg`, `putGST_field`, `putCR321`, `set_AV_CR6`, `vectorGuestRegOffset`.
- Addressing and memory helpers: `ea_rAor0_idxd`, `addr_align`, `load`, `store`, `mkNarrowTo32`, `mkNarrowTo8`.
- VEX IR constructors and IROps: `newTemp`, `assign`, `mkexpr`, `mkU*`, `mkV128`, `unop`, `binop`, `triop`, `qop`, `mkIRExprCCall`, `mkIRExprVec_*`, `unsafeIRDirty_0_N`, and a large set of vector integer/FP/crypto/BCD IROps.
- Numeric/vector helper routines: `expand8Ux16`, `expand8Sx16`, `expand16Ux8`, `expand16Sx8`, `breakV128to4x64U/S`, `mkV128from4x64U/S`, `Abs_Zero_Vector`, `absI64`, `dnorm_adj_Vector`, `negate_Vector`, `calculate_XER_CA_64`, and quad-precision compare helpers.
- Clean/dirty helpers through `VexAbiInfo`: `ppc32g_dirtyhelper_LVS`, `ppc64g_dirtyhelper_LVS`, `vbpermq_clean_helper`, `extract_bits_under_mask`, BCD validation/conversion helpers, and TM failure helpers.

## Notable Implementation Details

- Element loads (`lvebx`, `lvehx`, `lvewx`) load the whole aligned vector because non-selected destination bytes are undefined.
- Element stores compute lane index differently for host endianness before shifting the source vector down to the stored byte/halfword/word.
- `vperm`, `vpermr`, `xxperm`, and `xxpermr` mask steering values to 0-15 before `Iop_Perm8x16`, both to satisfy IR semantics and to hide irrelevant bits from Memcheck.
- Many wide operations are decomposed explicitly: 128-bit sums use 64-bit halves and carry detection, extended word divides shift operands before scalar division, and modulo operations compute `a - quotient * b`.
- `vbpermq` uses a clean helper rather than pure IROps because the previous IROp expansion exhausted internal temporary storage when several `vbpermq` instructions appeared in sequence.
- BCD code carefully avoids 64-bit compares in some paths for 32-bit mode, using 32-bit comparisons or helper functions when required.
- FP vector arithmetic consistently wraps inputs/results with `dnorm_adj_Vector`; however, comments note denormal handling still needs attention for `vexptefp` and `vlogefp`.
- The VSX `vsx_xx2[]` array is annotated as sorted by opcode and is intended for `get_VSX60_opc2()` outside this range.

## Risks And Gaps

- Saturating integer operations frequently include `TODO: set VSCR[SAT]`; the translated arithmetic result is produced but the VSCR saturation bit is not modeled in these cases.
- Transactional memory behavior is intentionally approximate: `tbegin.` always fails and all other TM instructions here are no-ops. This is practical for failure-path execution but not faithful for programs depending on successful transactions.
- BCD and decimal conversion logic is complex and branch-heavy; correctness depends on helper semantics for `is_BCDstring128`, zoned/national conversions, rounding, and overflow detection. Invalid BCD inputs sometimes force hardware-matching values such as zero despite architectural undefinedness.
- `copy_MSB_bit_fields` asserts on unsupported element size; callers in this chunk pass only 8/16/32/64.
- Several instructions emulate behavior through manual lane extraction and shifts. These are sensitive to lane ordering, IBM bit numbering, and host endianness assumptions.
- Floating-point estimate/log/exp instructions rely on VEX IROps and denormal adjustment wrappers, with comments indicating incomplete denormal-handling review.
- Many functions reject unexpected encodings only after some input temporaries have already been assigned; this is normal in VEX translation but means validation is interleaved with IR construction.

## Unresolved Cross-Chunk References

- The chunk begins in the middle of the preceding VSX permute/misc decoder; the function header and earlier cases are outside this range.
- The top-level PPC dispatcher that decides when to call each `dis_av_*`, `dis_vx_*`, `dis_VSR_byte_mask`, and `dis_transactional_memory` helper is outside this chunk.
- Feature/ISA gating for these instruction groups is not visible here; this chunk mostly assumes the caller has routed legal candidate instructions.
- Definitions of key helper functions/macros and VEX IROps are outside the range, including register accessors, CR helpers, BCD helpers, quad-precision compare helpers, `generate_TMreason`, `storeTMfailure`, and the clean/dirty helper implementations.
- The `vsx_xx2[]` table starts at the end of the chunk and continues after line 33915, along with likely sibling VSX opcode tables and lookup logic.
