# Chunk Research: chunk_1562d0e9ccfb_0006

Source: `sources/valgrind/VEX/priv/guest_ppc_toIR.c`  
Line range: 33916-38280

## Scope

This chunk covers the tail of the PowerPC VEX guest-to-IR translator. It starts in the VSX opcode metadata tables, defines several late PowerISA 3.0/3.1 helper decoders, contains almost all of the top-level `disInstr_PPC_WRK` primary-opcode dispatch, and ends with the exported `disInstr_PPC` wrapper.

The code is not a standalone module: it depends heavily on helper APIs, macros, global translator state, and instruction-family decoders defined in earlier chunks of the same file.

## Local APIs and Decoder Helpers

### VSX opcode table and normalization

- `vsx_xx2[]` tail and `vsx_xx3[]` map normalized VSX extended opcodes to mnemonic strings. The arrays are required to remain sorted because later binary searches assume sorted order.
- `VSX_XX2_LEN` and `VSX_XX3_LEN` compute table lengths.
- `findVSXextOpCode_xx2(UInt opcode)` and `findVSXextOpCode_xx3(UInt opcode)` perform binary search over those tables and return either a table index or `-1`.
- `get_VSX60_opc2(UInt opc2_full, UInt theInstr)` normalizes the 10-bit VSX opcode field for primary opcode `0x3C` instructions. It applies several opcode masks for XX2, XX3, and XX4 forms, handles special encodings such as `xsiexpdp`, vector compare forms with record bits, `xxsldwi`, `xxpermdi`, `xvtstdcsp`, `xvtstdcdp`, and `xxsel`, then panics if no normalized opcode can be derived.

### Vector double extract helper

`dis_vec_extract_insert(UInt prefix, UInt theInstr)` decodes ISA 3.1 vector extract-from-double-vector instructions selected by low 6 opcode bits:

- `0x18/0x19`: `vextdubvlx`, `vextdubvrx`
- `0x1A/0x1B`: `vextduhvlx`, `vextduhvrx`
- `0x1C/0x1D`: `vextduwvlx`, `vextduwvrx`
- `0x1E/0x1F`: `vextddvlx`, `vextddvrx`

The function:

- Extracts `VRT`, `VRA`, `VRB`, and a GPR index register from VA-form fields.
- Converts vector register numbers to VSR addresses by adding 32.
- Reads `vA` and `vB` using `getVSReg`.
- Masks the GPR byte index with `0x1F`, treating `vA|vB` as a 32-byte source.
- For left-indexed operations, converts to right-index ordering by subtracting from `31`.
- Builds a byte/halfword/word/doubleword result with repeated `extractBytefromV256`, shifts, and ORs.
- Writes the result as the high 64 bits of a V128 destination via `putVSReg(vT_addr, Iop_64HLtoV128(res_tmp, 0))`.

### String isolate and clear helpers

`dis_string_isolate(UInt prefix, UInt theInstr)` handles:

- `vstribl[.]`, `vstribr[.]`: isolate a byte string up to the first zero byte from left or right.
- `vstrihl[.]`, `vstrihr[.]`: same concept for halfword elements.
- `vclrlb`, `vclrrb`: clear bytes from the left or right according to a GPR count.

The implementation builds an all-ones V128 mask, locates the first zero element through `locate_vector_ele_eq`, computes a shift count, masks the source vector, and optionally writes condition register field 6 when the record bit is set. For `vclrlb/vclrrb`, it treats the instruction's `vB_addr` field as a GPR, builds a shift amount from `16 - rB`, handles `rB > 16` with an all-zero result mask, and stores the result with `putVReg`.

### Test least significant bits by byte

`dis_test_LSB_by_bit(UInt prefix, UInt theInstr)` recognizes exactly `xvtlsbb BF,vB` by checking primary opcode `0x3C`, secondary pattern `0x1DB`, and instruction selector `2`. It:

- Reads a full VSR with `getVSReg`.
- Iterates over 16 byte lanes.
- Extracts each byte LSB.
- Accumulates `all_true` and `all_false` I1 chains.
- Stores the condition result into the requested CR field with bit 3 set for all LSBs true and bit 1 set for all LSBs false.

### VSX accumulator and matrix prefix helper

`dis_vsx_accumulator_prefix(UInt prefix, UInt theInstr, const VexAbiInfo* vbi, Bool ACC_mapped_on_VSR)` dispatches ISA 3.1 MMA/accumulator operations. It covers three broad instruction groups:

- Non-prefixed primary opcode `0x3B` matrix GER operations: `xvi4ger8`, `xvi8ger4`, `xvi16ger2*`, `xvf16ger2*`, `xvbf16ger2*`, `xvf32ger*`, and `xvf64ger*`.
- Prefixed primary opcode `0x3B` `pmx...` matrix forms, using mask fields from the prefix word and forwarding a combined operation code to matrix helpers.
- Non-prefixed primary opcode `0x1F`, opcode `0xB1` accumulator moves/control: `xxmfacc`, `xxsetaccz`, and `xxmtacc`.

For most matrix instructions it calls `vsx_matrix_ger`. For 64-bit floating-point matrix forms it calls `vsx_matrix_64bit_float_ger`, passing `rA` and `rA+1` as source VSRs. Accumulator state is read or written through `getACC` and `putACC`; this chunk sets `ACC_mapped_on_VSR` to `True` in `disInstr_PPC_WRK`, so accumulator storage is currently modeled through VSRs.

### PVC generation helper

`dis_vector_generate_pvc_from_mask(UInt prefix, UInt theInstr, const VexAbiInfo* vbi)` decodes:

- `xxgenpcvbm`
- `xxgenpcvhm`
- `xxgenpcvwm`
- `xxgenpcvdm`

It extracts a target extended VSX register, source vector register, and immediate field, then delegates to `vector_gen_pvc_mask`, which is noted to use a dirty helper and write the target register itself.

### Copy/paste/cpabort helper

`dis_copy_paste(UInt prefix, UInt theInstr, const VexAbiInfo* vbi)` implements ISA 3.0 64-bit-only `copy`, `paste.`, and `cpabort`:

- Requires no prefix through `PREFIX_CHECK`.
- Computes the effective address with `ea_rAor0_idxd`.
- Panics if reached in non-64-bit mode.
- Maps decoded instructions to `COPY_INST`, `PASTE_INST`, or `CPABORT_INST`.
- Calls `copy_paste_abort_dirty_helper` through `unsafeIRDirty_1_N`.
- For `copy`, marks a 128-byte `Ifx_Read` memory effect; for `paste.`, marks `Ifx_Write`; for `cpabort`, no memory effect is declared.
- Inserts a synthetic `IRStmt_Exit` guarded by impossible upper return bits to force Memcheck to check definedness of the helper return path.
- For `paste.`, updates CR0: bit 0 from `XER_OV`, bits 3:1 from the helper-returned CR0 subset.

### Prefixed nop helper

`dis_nop_prefix(UInt prefix, UInt theInstr)` recognizes valid `pnop` prefixed instructions:

- Prefix must be present.
- Prefix bits `[6:7]` must be `3`.
- Prefix bits `[8:11]` and `[14:31]` must be zero.
- Suffix must not be a branch instruction.

It returns `True` for valid `pnop`, `PREFIX_NOP_INVALID` for invalid branch suffix, and `False` for non-pnop.

### DARN helper

`dis_darn(UInt prefix, UInt theInstr, const VexAbiInfo* vbi)` decodes ISA 3.0 `darn rD,L`:

- Rejects prefixed form via `PREFIX_CHECK`.
- Rejects reserved `L == 3`.
- Calls `darn_dirty_helper` with the `L` selector.
- Writes the returned 64-bit random value to the destination GPR.

## Top-Level Control Flow

### Exported wrapper: `disInstr_PPC`

`disInstr_PPC(...)` is the external translator entry point for one PPC instruction. It:

- Asserts architecture is `VexArchPPC32` or `VexArchPPC64`.
- Sets global translator state: `mode64`, `guest_code`, `irsb`, `host_endness`, `guest_CIA_curr_instr`, and `guest_CIA_bbstart`.
- Rejects 32-bit little-endian guest mode early.
- Checks that guest hardware capability flags are from the correct PPC32/PPC64 namespace.
- Calls `disInstr_PPC_WRK(delta, archinfo, abiinfo, sigill_diag_IN)` and returns its `DisResult`.

### Worker initialization

`disInstr_PPC_WRK(...)` sets local decode flags from `archinfo->hwcaps`:

- PPC64 always enables base floating point and may enable V, FX, GX, VX, DFP, ISA 2.07, ISA 3.0, ISA 3.1, and `scv`.
- PPC32 conditionally enables F/V/FX/GX/VX/DFP/ISA 2.07/ISA 3.0, but not ISA 3.1 or `scv`.
- Global `OV32_CA32_supported` is set from ISA 3.0 support.
- `ACC_mapped_on_VSR` is hardcoded `True`, with comments explaining that a future ISA could use a separate accumulator file.

The function initializes `DisResult` as `Dis_Continue`, fetches a 4-byte instruction using `getUIntPPCendianly`, resets `prefix`, and emits the starting address via `DIP`.

### Special Valgrind instruction preamble

Before normal decode, the worker recognizes Valgrind's 16-byte special-instruction preamble and a fifth word selector. Supported forms include:

- Client request: stops with `Ijk_ClientReq`.
- `guest_NRADDR`: writes `OFFB_NRADDR` into GPR3.
- Branch-and-link-to-noredir via r12 on little-endian hosts or r11 on big-endian hosts, stopping with `Ijk_NoRedir`.
- `guest_NRADDR_GPR2`: writes `OFFB_NRADDR_GPR2` into GPR3.
- IR injection: calls `vex_inject_ir`, marks current instruction for invalidation, and stops with `Ijk_InvalICache`.

These pseudo-instructions consume 20 bytes by advancing `delta` and setting `dres.len` or relying on the success path's 20-byte assertion.

### Prefix handling

If the first fetched word is a prefix word:

- Instruction size becomes `PREFIX_INST_SIZE` (8).
- The first word is saved as `prefix`.
- The next 4 bytes become `theInstr`.
- `dis_nop_prefix` is tried before normal suffix decoding.

After this, `opc1`, `opc2`, and `is_prefix` are computed from the suffix instruction and `prefix`.

### Primary opcode dispatch

The central switch on `opc1` maps primary opcodes to helper decoders. Each case checks architecture mode and capability flags, calls a more specific `dis_*` decoder, then jumps to `decode_success`, `decode_failure`, or one of the capability diagnostics.

Major groups covered in this chunk include:

- Integer arithmetic, compare, logical, rotate, shift, multiply-add, modulo, parity, byte reverse, byte compare, boolean set, logical-mask-bit, and PC-relative operations.
- Integer loads/stores, including prefixed load/store variants, DS-form 64-bit loads/stores, string load/store, load/store multiple, byte-reversed load/store, 128-bit load/store, and paired vector forms.
- Branch, system call/linkage, trap, memory synchronization, processor control, cache management, and transactional memory.
- Floating-point load/store, pair load/store, arithmetic, multiply-add, compare, tests, rounding/conversion, move, merge, FPSCR control, DFP scalar and quad instructions, and VSX scalar quad-precision instructions.
- VSX primary `0x3C` non-load/store operations, using `get_VSX60_opc2` to normalize extended opcodes and dispatch to VSX permute, compare, logic, scalar misc, scalar/vector arithmetic, conversion, vector compare, and vector misc decoders.
- AltiVec primary `0x04` operations, including vector arithmetic, polynomial multiply, shifts, logic, rotate, processor control, extract/insert element, floating-point arithmetic/conversion/compare, merge/splat/pack/unpack, crypto/hash, count/popcount/transpose, mask/bit operations, quadword arithmetic, BCD, string isolate/clear, and ISA 3.1 VSR byte-mask operations.
- ISA 3.0/3.1 special helpers local to this chunk: `darn`, `copy/paste/cpabort`, vector double extract, PVC generation, accumulator/matrix operations, `xvtlsbb`, and `pnop`.

### Decode exits

Capability failure labels (`decode_noF`, `decode_noV`, `decode_noVX`, `decode_noFX`, `decode_noGX`, `decode_noDFP`, `decode_noP8`, `decode_noP9`, `decode_noIsa3_1`) assert the corresponding capability is absent, optionally print a diagnostic, and fall into `not_supported`.

`decode_failure` recomputes `opc1` and low 11-bit secondary opcode, optionally reports an unhandled prefixed or word instruction, then falls into `not_supported`.

`not_supported` restores `PPC_GST_CIA` to `guest_CIA_curr_instr`, returns length `0`, stops translation with `Dis_StopHere`, and sets `Ijk_NoDecode`.

`decode_success` updates CIA by `inst_size` for continuing instructions, leaves CIA alone for stop-here cases, prints a trailing newline, and fills `dres.len` with `inst_size` unless a 20-byte special instruction already set the length.

## State and Side Effects

Global state read or written in this chunk:

- `mode64`: set in `disInstr_PPC`, consumed throughout decode for type and instruction availability.
- `guest_code`: set in `disInstr_PPC`, read by `disInstr_PPC_WRK` for instruction fetch and special preamble checks.
- `irsb`: set in `disInstr_PPC`, used indirectly by all IR construction helpers.
- `host_endness`: set in `disInstr_PPC`, used for special branch-to-noredir and IR injection behavior.
- `guest_CIA_curr_instr` and `guest_CIA_bbstart`: set from `guest_IP` and `delta`, then used for CIA updates, special instruction lengths, exits, and no-decode recovery.
- `OV32_CA32_supported`: updated per instruction from ISA 3.0 support.

Guest state written directly in this chunk includes:

- GPRs via `putIReg`, especially special preambles and `darn`.
- VSR/vector registers via `putVSReg` and `putVReg`.
- ACC state via `putACC` and `getACC`-to-`putVSReg` transfers.
- CIA via `putGST(PPC_GST_CIA, ...)`.
- LR via `putGST(PPC_GST_LR, ...)` for no-redirection call pseudo-instruction.
- CR/FPSCR fields through `putGST_field`, `putCR0`, and `putCR321`.
- Cache-invalidation metadata through `OFFB_CMSTART` and `OFFB_CMLEN` in the IR injection special instruction.

Dirty helpers used in this chunk:

- `copy_paste_abort_dirty_helper`
- `darn_dirty_helper`
- Matrix and PVC helpers reached through earlier wrappers: `vsx_matrix_ger`, `vsx_matrix_64bit_float_ger`, and `vector_gen_pvc_mask`

Memory effects are explicit for copy/paste helper calls and implicit in many family decoders called from the main switch.

## Dependencies Visible in This Chunk

Earlier-in-file dependencies:

- Bitfield and instruction helpers: `IFIELD`, `ifieldOPC`, `ifieldOPClo*`, `ifieldReg*`, `PrefixType`, `prefix_instruction`, `WORD_INST_SIZE`, `PREFIX_INST_SIZE`, `pType*`, `PREFIX_CHECK`, `ISA_3_1_PREFIX_CHECK`, `PREFIX_NOP_INVALID`.
- IR construction helpers: `newTemp`, `assign`, `stmt`, `mkexpr`, `mkU*`, `unop`, `binop`, `IRExpr_ITE`, `unsafeIRDirty_1_N`, `mkIRExprVec_*`.
- Guest state helpers: `getIReg`, `putIReg`, `getVReg`, `putVReg`, `getVSReg`, `putVSReg`, `getACC`, `putACC`, `putGST`, `putGST_field`, `putCR0`, `putCR321`, `getCRbit`, `getXER_OV`, `getXER_SO`.
- Vector helpers: `extractBytefromV256`, `locate_vector_ele_eq`, `vector_gen_pvc_mask`, `vsx_matrix_ger`, `vsx_matrix_64bit_float_ger`.
- Effective address and helper ABI utilities: `ea_rAor0_idxd`, `fnptr_to_fnentry`.
- Many instruction-family decoders: `dis_int_*`, `dis_fp_*`, `dis_dfp_*`, `dis_vx*`, `dis_av_*`, `dis_branch`, `dis_syslink`, `dis_trap`, `dis_memsync`, `dis_proc_ctl`, `dis_cache_manage`, `dis_transactional_memory`, and others.

External/VEX dependencies:

- `IRSB`, `IRType`, `IRTemp`, `IRExpr`, `IRDirty`, `DisResult`, `VexArchInfo`, `VexAbiInfo`, `VexEndness`, `VexArch`.
- `VEX_HWCAPS_PPC*` flags and PPC guest-state offsets/macros.
- IR ops such as `Iop_64HLtoV128`, `Iop_ShlV128`, `Iop_ShrV128`, `Iop_AndV128`, `Iop_And64`, `Iop_Cmp*`, and conversion ops.
- Jump kinds including `Ijk_NoDecode`, `Ijk_ClientReq`, `Ijk_NoRedir`, `Ijk_InvalICache`, `Ijk_SigTRAP`, and `Ijk_Boring`.

## Risks and Edge Cases

- `get_VSX60_opc2` calls `vpanic` for unknown normalized VSX opcodes. Because it is used during normal opcode `0x3C` decode, an incorrect table/mask classification can turn an otherwise graceful `NoDecode` into a hard translator panic.
- The VSX opcode arrays must stay sorted. The code comments mention this, but no local assertion verifies it.
- Line 33967 comment says "opcocde"; harmless, but it is documenting a correctness-critical sort invariant.
- `dis_vec_extract_insert` creates and assigns `rC`, but later recomputes `getIReg(rC_addr)` directly for `byte_index`; the `rC` temp is unused.
- `dis_vec_extract_insert` left-indexed multi-byte cases subtract additional byte offsets after converting `31 - byte_index`. If `byte_index` is near the left/right boundary, the intermediate unsigned indexes can underflow. This may be intentional wrapping semantics through `extractBytefromV256`, but the chunk does not document that invariant locally.
- `dis_vec_extract_insert` prints raw vector registers for the first `vextdubvlx` DIP line and VSR-addressed registers for the other cases. If `DIP` output is meant to show architectural vector register numbers, this is inconsistent.
- `dis_string_isolate` writes CR field 6 when `Rc` is set. The `vclrlb/vclrrb` cases do not assign `cc`; this relies on those encodings not using record form or on reserved bits being rejected elsewhere. That dependency is not evident inside the helper.
- In opcode `0x3E`, `UChar b1_0 = IFIELD(theInstr, 2, 0);` appears suspicious because other code uses `IFIELD(theInstr, 0, 2)` to read bits `[30:31]`. If `IFIELD` expects `(start,width)`, width zero means this test may always be zero or otherwise depend on macro behavior. This affects `std/stdu/stq` dispatch.
- In opcode `0x1F`, `setbc/setbcr/setnbc/setnbcr` uses `if (!allow_isa_3_0) goto decode_noIsa3_1;`, so the diagnostic label says Power10/ISA 3.1 even though the checked capability is ISA 3.0. This looks like a likely copy/paste diagnostic bug.
- Several prefixed forms are gated by `ISA_3_1_PREFIX_CHECK`, but not all cases that call prefix-capable helpers visibly check `allow_isa_3_1` in the same branch. Some correctness is delegated to helper decoders.
- `dis_copy_paste` panics if reached in non-64-bit mode even though callers check `mode64`; this is defensive but could convert a future misroute into a hard failure.
- The synthetic `IRStmt_Exit` in `dis_copy_paste` is intentionally not expected to execute. It is subtle and tied to Memcheck definedness behavior; optimization or helper contract changes could break the diagnostic hack.
- `dis_transactional_memory` is passed `getUIntPPCendianly(&guest_code[delta + 4])`, so it peeks at the following instruction word. This assumes enough bytes are available in the translation buffer and that transactional-memory decoding owns that lookahead.
- The 20-byte special instruction path relies on `decode_success` accepting only `dres.len == 0` or `dres.len == 20`. Any future special form with a different synthetic length would trip the assertion.
- 32-bit little-endian PPC is rejected outright in `disInstr_PPC`. That is a deliberate architecture limitation but important for callers.

## Unresolved Cross-Chunk References

- Full definitions for the beginning of `vsx_xx2[]` and all constants such as `XVI4GER8`, `XVF64GERNN`, `MATRIX_*`, `COPY_INST`, `PASTE_INST`, and `CPABORT_INST` are outside this chunk.
- Semantics of `extractBytefromV256`, especially index wrapping/out-of-range behavior, are needed to validate vector double extract boundary cases.
- `locate_vector_ele_eq` behavior is needed to confirm whether string isolate returns `max elements` exactly as assumed by this helper and how right-indexed element positions are numbered.
- `putACC/getACC` and the earlier ACC guest-state mapping determine whether `ACC_mapped_on_VSR=True` fully aliases accumulator and VSR state as ISA 3.1 expects.
- The family decoders called from `disInstr_PPC_WRK` own most actual IR generation; this chunk mainly routes to them. Per-instruction side effects for most opcodes must be researched in their defining chunks.
- Prefix validation details are split between this switch, `PrefixType`, `prefix_instruction`, `PREFIX_CHECK`, `ISA_3_1_PREFIX_CHECK`, and each prefix-capable family decoder.
- Dirty helper implementations for copy/paste, DARN, PVC generation, and matrix GER operations are not in this chunk; their host feature assumptions and memory/state effects must be checked separately.
- The exact `IFIELD` macro signature is outside the chunk and is necessary to confirm the suspicious `IFIELD(theInstr, 2, 0)` use in the `0x3E` primary opcode case.
