# Chunk Research: chunk_9bcbddc33b4b_0002

Source: `sources/valgrind/VEX/priv/guest_s390_toIR.c`
Line range: 9394-18288

## Scope

This chunk is the middle-late body of the s390x guest-to-IR translator. It defines many `static` IR generation helpers for scalar, floating-point, decimal-floating-point, string, atomic, vector, crypto/facility, and special pseudo-instruction lowering. The chunk ends inside the two-byte decoder, immediately after it begins dispatching opcode `0x0e` to `s390_irgen_MVCL`.

## APIs and Entry Points

The public surface in this chunk is internal to the translator: each `s390_irgen_*` function lowers one s390x instruction or a small instruction family into VEX IR using shared builder helpers such as `newTemp`, `assign`, `mkexpr`, `load`, `store`, `binop`, `unop`, `triop`, `qop`, `stmt`, `IRStmt_Dirty`, `put_*`, and `get_*`.

Major scalar and control helpers include:

- `s390_irgen_SVC`, `s390_irgen_IPM`, and special-op handlers `s390_irgen_client_request`, `s390_irgen_guest_NRADDR`, `s390_irgen_call_noredir`, `s390_irgen_inject_ir`.
- Test-under-mask helpers `s390_irgen_TM`, `s390_irgen_TMY`, `s390_irgen_TMHH`, `s390_irgen_TMHL`, `s390_irgen_TMLH`, `s390_irgen_TMLL`.
- Multiple-register load/store helpers for GPRs and access registers: `LM`, `LMY`, `LMH`, `LMG`, `STM`, `STMY`, `STMH`, `STMG`, `LAM`, `LAMY`, `STAM`, `STAMY`.
- Divide helpers `s390_irgen_divide_64to32`, `s390_irgen_divide_128to64`, `s390_irgen_divide_64to64` plus instruction wrappers `DR`, `D`, `DLR`, `DL`, `DLG`, `DLGR`, `DSGR`, `DSG`, `DSGFR`, `DSGF`.
- Atomic compare-and-swap helpers `s390_irgen_cas_32`, `CS`, `CSY`, `CSG`, `s390_irgen_cdas_32`, `CDS`, `CDSY`, `CDSG`.
- Bit and address helpers `FLOGR`, `POPCNT`, `CLZG`, `CTZG`, `BEXTG`, `BDEPG`, and indexed-address family `LXAB/LXAH/LXAF/LXAG/LXAQ/LLXAB/LLXAH/LLXAF/LLXAG/LLXAQ`.

Floating-point helper families include:

- FPC and FPR movement/control: `EFPC`, `SFPC`, `LFPC`, `STFPC`, `SRNM`, `SRNMB`, `SRNMT`, `LER/LDR/LDER/LXR`, `LE/LD/LDE/LEY/LDY`, zero/load/store variants.
- BFP scalar arithmetic, compare, sign, conversion, and rounding helpers for 32/64/128-bit formats. Examples: `AEBR/ADBR/AEB/ADB`, `SEBR/SDBR/SEB/SDB`, `DEBR/DDBR/DEB/DDB`, `MEEBR/MDBR/MEEB/MDB`, `AXBR/DXBR/MXBR/SXBR`, `CxBR/CxB`, `FIEBRA/FIDBRA/FIXBRA`, integer-to-float and float-to-integer conversion families, `TCEB/TCDB/TCXB`, `LDGR/LGDR`, `CPSDR`, `CVB/CVBY/CVD/CVDY`.
- DFP arithmetic/comparison/conversion/test helpers for D32/D64/D128, including `ADTRA/AXTRA`, `CDTR/CXTR`, `DDTRA/DXTRA`, `MDTRA/MXTRA`, `SDTRA/SXTRA`, `QADTR/QAXTR`, significance rounding, exponent/significand extract/insert, length conversions, and DFP test-data-class/group functions.

String and memory movement helpers include:

- Fixed/execute-form string helpers: `CLC`, `CLC_EX`, `MVC`, `MVC_EX`, `MVCIN`, `MVCIN_EX`, `XC`, `XC_EX`, `NC`, `NC_EX`, `OC`, `OC_EX`, `TR`, `TR_EX`, and optimized same-location zeroing `XC_sameloc`.
- Long/extended string instructions: `CLCL`, `CLCLE`, `MVCL`, `MVCLE`, `MVST`, `SRST`, `CLST`, `MVCRL`, `CKSM`.
- Execute support: `s390_irgen_EX_SS`, `s390_irgen_EX`, `s390_irgen_EXRL`.
- Translation/Unicode helpers: `TROO`, `TRTO`, `TROT`, `TRTT`, `TRE`, `CU12`, `CU14`, `CU21`, `CU24`, `CU41`, `CU42`, and CCall wrappers around `s390_do_cu*` helpers.

Vector helpers form the largest API group:

- Basic vector load/store/element operations: `VL`, `VLR`, `VST`, `VLREP`, `VLE*`, `VLEI*`, `VLGV`, `VLVG`, `VLVGP`, `VLM`, `VSTM`, `VLL`, `VSTL`, `VLBB`, `VLRL/VLRLR`, `VSTRL/VSTRLR`, `VGEF/VGEG`, `VSCEF/VSCEG`, `VSTEB/VSTEH/VSTEF/VSTEG`.
- Vector permutation/packing/unpacking/selecting: `VGBM`, `VGM`, `VLLEZ`, `VMRH/VMRL`, `VPK`, `VPKS`, `VPKLS`, `VPERM`, `VPDI`, `VSEG`, `VUP*`, `VREP`, `VREPI`, `VSEL`, `VBLEND`, `VGEM`.
- Vector integer/logical/arithmetic/compare/shift families: `VX/VN/VO/VOC/VNN/VNO/VNX/VNC`, `VA/VS`, `VMX/VMXL/VMN/VMNL`, `VAVG/VAVGL`, `VLC/VLP`, `VCEQ/VCH/VCHL`, `VCLZ/VCTZ/VPOPCT`, `VML/VMLH/VMH/VMO/VMLO`, `VES*`, `VERLL*`, `VSL/VSRL/VSRA`, `VERIM`, `VEC/VECL`, `VSLB/VSRLB/VSRAB`, `VSLDB/VSLD/VSRD`, widening multiply-add families, `VSUM/VSUMG/VSUMQ`, `VTM`, `VAC/VACC/VACCC`, `VSBI/VSCBI/VSBCBI`, `VCKSM`, `VEVAL`, and vector division/remainder `VD/VDL/VR/VRL`.
- Vector string and search helpers: shared `s390_irgen_VStrX` for `VSTRC`, `VFAE`, `VFEE`, plus `VFENE`, `VISTR`, `VSTRS`.
- Vector floating-point helpers: `s390_vector_fp_convert`, `s390x_vec_fp_binary_op`, `s390x_vec_fp_unary_op`, `s390_vector_fp_mulAddOrSub`, and wrappers for conversion, rounding, sign operations, add/sub/mul/div/sqrt, fused multiply-add/subtract, scalar compare `WFC/WFK`, vector compare `VFCE/VFCH/VFCHE`, test data class immediate `VFTCI`, and min/max `VFMIN/VFMAX`.
- Vector enhanced/NNPA byte-order and conversion helpers: `s390_byteswap_elements`, `s390_reverse_elements`, `VLBR`, `VSTBR`, `VLER`, `VSTER`, `s390_insert_byteswapped`, `VLEBRH/F/G`, `VLBRREP`, `VLLEBRZ`, `VSTEBRH/F/G`, `VCNF`, `VCLFNH`, `VCFN`, `VCLFNL`, `VCRNF`, and shared dirty-helper wrapper `s390_irgen_VCxx`.

Facility/extension wrappers in this range include `STFLE`, `PRNO`, `DFLTCC`, `NNPA`, crypto/MSA instructions `KM`, `KMC`, `KIMD`, `KLMD`, `KMAC`, `PCC`, `KMCTR`, `KMO`, `KMF`, `KMA`, `KDSA`, plus no-op treatment for `BPP`, `BPRP`, `NIAI`, and `PPA`.

The chunk closes by starting `s390_decode_2byte_and_irgen`, which decodes two-byte opcodes and dispatches to helpers defined across this and earlier chunks.

## Control Flow

Most helpers are straight-line lowering routines: read guest registers or memory, compute IR expressions, write guest state, and optionally update the s390 condition code.

Several instruction families emit explicit simulated loops:

- `CLC_EX`, `MVC_EX`, `MVCIN_EX`, `TR_EX`, `s390_irgen_xonc`, `MVCRL`, `CKSM`, and many string helpers use hidden counter guest state via `get_counter_*` and `put_counter_*`, then call `iterate_if` or `iterate`.
- `CLCL`, `CLCLE`, `MVCL`, `MVCLE`, `SRST`, `CLST`, `MVST`, Unicode conversion helpers, and translation helpers combine early exits with `next_insn_if` and loop continuation with `iterate`.
- Loops protect loads where architectural length can be zero by reading from `guest_IA_curr_instr` as a harmless dummy address before selecting pad bytes.

`EX`/`EXRL` are unusual. `s390_irgen_EX` reconstructs the target instruction bytes, uses `s390x_dirtyhelper_EX` to save/validate the target, restarts translation when the target or register-modified target changed, and special-cases common SS-format string instructions by calling `s390_irgen_EX_SS`. Otherwise it calls `s390_decode_and_irgen` recursively on `last_execute_target` bytes. `EXRL` can prefetch the target from a relative address and seed `last_execute_target`/`guest_IA_rel_base`.

Atomic compare-and-swap helpers emit `IRStmt_CAS` and use `yield_if` when the compare fails, matching architectural retry/yield behavior.

Many vector and facility helpers first check host facility globals. Missing support calls `emulation_failure(...)` and returns without emitting normal semantics. Supported but complex operations often emit an `IRDirty` call to `s390x_dirtyhelper_vec_op` or other helpers with explicit `fxState` read/write metadata.

Special pseudo-instructions stop the current block by setting `dis_res->whatNext` and `dis_res->jk_StopHere`; `inject_ir` also invalidates the current translation.

## State and Side Effects

Guest architectural state touched in this chunk includes:

- General-purpose registers through `get_gpr_*` and `put_gpr_*`, including byte/halfword/word/doubleword slices.
- Floating-point registers and FPC through `get_fpr_*`, `put_fpr_*`, `get_fpc_w0`, `put_fpc_w0`.
- Decimal floating-point register views through `get_dpr_*` and `put_dpr_*`.
- Vector registers through `get_vr_*`, `put_vr_*`, and guest vector offsets in dirty-helper `fxState`.
- Access registers through `get_ar_w0` and `put_ar_w0`.
- Condition code state through `s390_cc_set_val`, `s390_cc_set`, `s390_cc_thunk_put*`, `s390_cc_thunk_fill`, and `s390_call_calculate_cc/cond`.
- Hidden translator loop/execute state: `guest_IA_curr_instr`, `guest_IA_next_instr`, `guest_CMSTART`, `guest_CMLEN`, `last_execute_target`, `guest_IA_rel_base`, and the hidden counter register accessed by `get_counter_*`/`put_counter_*`.

Memory side effects occur through ordinary `load`/`store`, `IRStmt_CAS`, and dirty helpers with memory annotations (`mFx`, `mAddr`, `mSize`, `fxState`). Clock, crypto, compression, NNPA, Unicode conversion, vector Galois-field, min/max, byte permute, and other complex instructions are delegated to host C helpers or extension handlers.

## Dependencies

This chunk depends on shared translator infrastructure from earlier/later parts of the same source file and VEX:

- IR constructors and statement emission: `newTemp`, `assign`, `mkexpr`, `mktemp`, `mkU*`, `mkV128`, `mkite`, `load`, `store`, `stmt`, `unsafeIRDirty_*`, `mkIRExprCCall`, `mkIRCAS`.
- Guest-state accessors: `get_gpr_*`, `put_gpr_*`, `get_fpr_*`, `put_fpr_*`, `get_dpr_*`, `put_dpr_*`, `get_vr_*`, `put_vr_*`, `get_ar_w0`, `put_ar_w0`, `get_counter_*`, `put_counter_*`, `put_IA`, `mkaddr_expr`.
- Condition-code machinery and conversion helpers: `s390_cc_*`, `convert_vex_bfpcc_to_s390`, `convert_vex_dfpcc_to_s390`, `encode_bfp_rounding_mode`, `encode_dfp_rounding_mode`, `get_bfp_rounding_mode_from_fpc`, `is_valid_rounding_mode`.
- Vector helper expressions: `s390_V128_*`, `s390_vr_get_type`, `s390_vr_get_ftype`, `s390_vr_is_cs_set`, `s390_vr_is_zs_set`, `s390_vr_is_single_element_control_set`, `s390_vr_loadWithLength`, `s390_vr_storeWithLength`, `s390_getCountToBlockBoundary`, `s390_checksum_add`.
- Decoder macros and functions: format extractors such as `RR_r1`, `RR_r2`, `SSa_*`, `I_i`, `addr_rel_long`, `s390_decode_and_irgen`.
- Host facility flags: `s390_host_has_mi3`, `s390_host_has_vxd`, `s390_host_has_vxe`, `s390_host_has_vxe2`, `s390_host_has_vxe3`, `s390_host_has_nnpa`, `s390_host_has_msa5`, `s390_host_has_msa8`, `s390_host_has_msa9`, `s390_host_has_msa12`, `s390_host_has_dflt`.
- Dirty/helper functions: `s390x_dirtyhelper_EX`, `s390x_dirtyhelper_STCK`, `s390x_dirtyhelper_STCKF`, `s390x_dirtyhelper_STCKE`, `s390x_dirtyhelper_CUxy`, `s390x_dirtyhelper_vec_op`, `s390_do_cvb`, `s390_do_cvd`, `s390_do_cu*`, `s390_do_ecag`.
- Extension dispatch constants: `S390_EXT_*`, `S390_VEC_OP_*`, and emulation warning/failure enums.

## Risks and Edge Cases

- The execute-instruction path relies on global `last_execute_target` and `guest_IA_rel_base` state. Correctness depends on invalidating/restarting when target bytes or target address change. Special SS fast paths use cached decoded fields from `last_execute_target`.
- Multiple string helpers use VEX `mkite`, whose operands are both representable/evaluated in generated IR. The code contains explicit dummy-address workarounds for zero-length cases; similar changes elsewhere must preserve this pattern to avoid invalid guest loads.
- Many loops compare the pre-increment counter or length value after writing updated counter state. Off-by-one behavior is architectural and easy to disturb, especially because s390 SS lengths are commonly encoded as length-minus-one.
- CAS/CDS/CDSG correctness depends on big-endian `Iend_BE`, result ordering of high/low words, and yielding on failed compare.
- FPR pair and GPR pair validity is enforced with `s390_insn_assert`. Missing or misplaced assertions can translate architecturally invalid register pairs into silently wrong state.
- Rounding-mode validation is inconsistent by design across BFP and DFP conversions: some parameters are asserted, while some DFP m3 parameters are unused or handled through `encode_dfp_rounding_mode`.
- Several vector operations manually emulate 128-bit or lane behavior because VEX lacks a direct Iop. These are dense and sensitive to lane order, big-endian byte numbering, element-size `m` fields, and mask semantics.
- Dirty-helper calls must declare `mFx`/`mAddr`/`mSize` or `fxState` accurately for optimization, dependency tracking, and definedness checking. Several helper paths use a `cc` temp even when the helper does not visibly feed CC; future edits should verify whether the dirty helper actually returns meaningful CC.
- Host facility guards determine whether code emits semantics or an emulation failure. Decoder-level facility checks in other chunks must stay aligned with these helper-level checks.
- Some instructions are intentionally no-ops (`BPP`, `BPRP`, `NIAI`, `PPA`) or delegated to `extension(...)`; semantic coverage depends on extension implementations outside this chunk.
- `POPCNT` has a host-accelerated path for MI3 and a software path with different reduction widths depending on `m3`; condition-code and destination semantics must stay aligned between paths.
- `s390_irgen_VGM` computes `all_one` using shifts dependent on `max_idx`; the asserted `m4 <= 3` prevents undefined 64-bit shift cases.
- `s390_irgen_VDx` suppresses bad divisions when IDC is set by masking divisors and dividends; without IDC, division by zero/overflow behavior is delegated to VEX op behavior or extension semantics.
- `s390_irgen_CTZG` uses a CLZ-based expression for trailing zeros; zero input should be checked against expected s390 semantics in the merged report or tests.

## Unresolved Cross-Chunk References

- Decoder integration is incomplete in this chunk. `s390_decode_2byte_and_irgen` starts here but continues after line 18288, so the complete opcode-to-helper mapping is outside this chunk.
- Several helpers called here are defined outside the requested range, including core CC thunk implementations, register accessors, vector helper expression builders, `s390_irgen_PFPO`, `s390_irgen_BCTR`, `s390_irgen_BCR`, `s390_irgen_BASR`, `system_call`, `extension`, `restart_if`, `yield_if`, and `emulation_failure`.
- Dirty helper implementations and extension semantics are outside this chunk, especially `s390x_dirtyhelper_vec_op`, Unicode conversion helpers, clock helpers, crypto/compression/facility extension handlers, and NNPA operations.
- The exact layout of `s390x_vec_op_details_t` and the meaning of serialized fields are defined elsewhere; this chunk only populates the fields.
- Host facility detection and STFLE reporting consistency depend on code outside this range. The in-file comment before special instructions explicitly notes that new facility-dependent instructions may require `do_extension_STFLE` updates elsewhere.
- Earlier/later chunks likely contain the declarations of globals such as `last_execute_target`, `guest_IA_rel_base`, `guest_IA_curr_instr`, `guest_IA_next_instr`, `dis_res`, and `irsb`; this chunk relies on their shared translator lifetime.
