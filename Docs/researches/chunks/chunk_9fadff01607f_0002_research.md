# Chunk Research: chunk_9fadff01607f_0002

Source path: `sources/valgrind/VEX/priv/guest_amd64_toIR.c`
Line range: 7804-15069

## Scope

This chunk is a large middle slice of the AMD64-to-VEX IR translator. It starts inside the tail of `dis_MMX`, covers scalar integer helpers, bit operations, conditional moves, atomic-ish read/modify/write instruction generators, segment-register stubs, return generation, generic SSE/SSE2 helper routines, MXCSR and XSAVE/FXSAVE/XRSTOR/FXRSTOR support, and then enters the noinline `dis_ESC_0F__SSE2` opcode decoder. The range ends mid-implementation of opcode `0F F5` (`PMADDWD`) inside that decoder.

The chunk is executable translator logic, not runtime guest code. Its APIs are all file-local `static` helpers that emit VEX IR statements, temporaries, loads, stores, dirty helper calls, guarded exits, and guest-state writes.

## APIs And Helpers Defined

- MMX tail of `dis_MMX`: completes handling for unpack, logical, packed-shift, immediate-shift, and `maskmovq` opcodes, then sets `*decode_ok` or returns failure.
- Double-shift helpers: `shiftL64_with_extras`, `shiftR64_with_extras`, and `dis_SHLRD_Gv_Ev` implement `SHLD/SHRD` style double-width shifts for 16/32/64-bit operands and flag thunk generation.
- Bit-test helpers: `BtOp`, `nameBtOp`, and `dis_bt_G_E` implement `BT/BTS/BTR/BTC`; `dis_bs_E_G` implements `BSF/BSR`.
- Integer/control helpers: `codegen_xchg_rAX_Reg`, `codegen_SAHF`, `codegen_LAHF`, `dis_cmpxchg_G_E`, `dis_cmov_E_G`, `dis_xadd_G_E`, `dis_mov_S_E`, and `dis_ret`.
- Generic SSE dispatch helpers: `requiresRMode`, `dis_SSE_E_to_G_all[_wrk/_invG]`, low-lane binary/unary variants, `dis_SSEint_E_to_G`, `findSSECmpOp`, `dis_SSE_cmp_E_to_G`, `dis_SSE_shiftG_byE`, and `dis_SSE_shiftE_imm`.
- SSE state helpers: `get_sse_roundingmode`, `put_sse_roundingmode`, vector break-up and construction helpers for `V128`, `V256`, 32/64-bit lanes, and 16-bit lane packing.
- SSSE3/SSE math helpers visible before later decoders: `dis_PMULHRSW_helper`, `dis_PSIGN_helper`, `math_PABS_*`, `math_PALIGNR_XMM`, unpack/shuffle/blend/multiply/add-sub helper families, PSHUFW/PSHUFD decoders, conversion decoders, `math_PSLLDQ`, `math_PSRLDQ`, `math_PINSRW_128`, and `math_PSADBW_*`.
- Alignment and lock helpers: `gen_SIGNAL_if_not_XX_aligned` plus 16/32/64 wrappers, and `can_be_used_with_LOCK_prefix`.
- MXCSR and extended-state helpers: `dis_STMXCSR`, `dis_LDMXCSR`, `gen_XSAVE_SEQUENCE`, `dis_XSAVE`, `dis_FXSAVE`, `gen_XRSTOR_SEQUENCE`, `dis_XRSTOR`, and `dis_FXRSTOR`.
- Mask/movemask helpers: `dis_MASKMOVDQU`, `dis_MOVMSKPS_128`, `dis_MOVMSKPS_256`, `dis_MOVMSKPD_128`, and `dis_MOVMSKPD_256`.
- Top-level partial API: `dis_ESC_0F__SSE2` begins at line 12447 and decodes many `0F xx` SSE/SSE2/MMX-extension opcodes through a visible partial `case 0xF5`.

## Control Flow

Most helpers follow the translator pattern: read opcode/modrm bytes from `guest_code` through `getUChar`, decode register vs memory with `epartIsReg`, call `disAMode` for effective addresses, emit IR with `assign`, `stmt`, `loadLE`, `storeLE`, guest register accessors, and return the advanced `delta`.

The visible `dis_MMX` tail uses a `switch (opc)` with strict prefix/size checks and a shared `mmx_decode_failure` label. Successful cases delegate to MMX helpers or inline `maskmovq`; failure sets `*decode_ok = False`, while success sets it true.

`dis_SHLRD_Gv_Ev` computes `SHLD/SHRD` by combining G and E operands into an effective double-width value. For 16/32-bit forms it constructs a 64-bit temporary manually; for 64-bit forms it uses the extra-bit shift helpers. It also computes a one-bit-less "subshift" value for carry/overflow flag derivation via `setFlags_DEP1_DEP2_shift`.

`dis_bt_G_E` has two important paths. Register destinations are copied to a temporary location on the guest stack, using a 288-byte red-zone-aware RSP adjustment, so the common byte-addressed bit logic can be reused. Memory destinations operate directly on the calculated byte address. For modifying forms, it writes via normal store or `casLE` when LOCK is valid; it then preserves OSZAP flags and updates carry from the fetched bit.

`dis_bs_E_G` loads the source, sets Z based on whether it is zero, and leaves the destination unchanged when the source is zero. For nonzero sources it uses `CtzNat64` for BSF or `63 - ClzNat64` for BSR after widening.

`dis_cmpxchg_G_E` and `dis_xadd_G_E` each split into register, unlocked memory, and locked memory paths. The locked memory paths emit CAS-style IR (`IRStmt_CAS` or `casLE`) and use the old memory value for flags and register results.

The SSE generic helpers abstract common register/memory flows for full-vector, low-32, low-64, unary, integer, compare, and packed-shift instructions. The compare path maps an immediate predicate to `(preZero, preSwap, op, postNot)` and then rewrites the IR op for scalar vs packed and 32-bit vs 64-bit lanes.

`gen_SIGNAL_if_not_XX_aligned` emits guarded exits to the current instruction RIP when required alignment is violated, using SIGBUS on ABI configurations that request it and SIGSEGV otherwise. `dis_XSAVE`, `dis_FXSAVE`, `dis_XRSTOR`, and `dis_FXRSTOR` use this for architectural alignment requirements before emitting save/restore sequences.

`dis_ESC_0F__SSE2` is a large opcode switch. Visible cases cover moves (`MOVUPS/UPD`, `MOVSS/SD`, `MOVL/HPS/PD`, `MOVAPS/APD`, `MOVD/Q`, `MOVNT*`), prefetch, conversions among integer/MMX/XMM/F32/F64 forms, ordered/unordered scalar compares, movemask, floating-point vector/scalar arithmetic and min/max/sqrt/reciprocal estimates, packed integer unpack/pack/compare/add/sub/mul/shift/logical operations, shuffle/extract/insert operations, `LDMXCSR/STMXCSR`, save/restore state, and mixed MMX-class SSE1/SSE2 opcodes.

## State And Data Effects

- Guest integer registers are read/written through `getIReg*`, `putIReg*`, `getIRegG/E`, and `putIRegG/E`, including architectural zero-extension behavior for 32-bit writes.
- MMX and XMM/YMM state is read/written via `getMMXReg`, `putMMXReg`, `getXMMReg`, lane accessors, `putXMMReg`, and `putYMMReg*`. Some MMX-class opcodes call `do_MMX_preamble`, while comments document exceptions such as some non-temporal stores.
- Guest flags are represented through `OFFB_CC_OP`, `OFFB_CC_DEP1`, `OFFB_CC_DEP2`, and `OFFB_CC_NDEP`. Helpers either install normal arithmetic flag thunks or explicitly materialize copied flag values for `BT`, `BSF/BSR`, `SAHF/LAHF`, and COMI/UCOMI.
- Guest memory is accessed through generated little-endian loads/stores. Atomic or locked paths use `casLE` or `IRStmt_CAS`; non-temporal stores are modelled as ordinary stores.
- RSP is temporarily modified by `dis_bt_G_E` for register bit-test destinations, then restored. `dis_ret` pops RIP from stack, adjusts RSP by `8 + imm`, emits red-zone ABI hinting, and marks the block as a return jump.
- SSE rounding state lives in `OFFB_SSEROUND`. MXCSR load/store is partial: only the rounding mode is represented, with helper calls `amd64g_create_mxcsr` and `amd64g_check_ldmxcsr`; unsupported MXCSR bits can cause emulation-warning side exits.
- XSAVE/FXSAVE write x87, MXCSR, XMM, and AVX upper halves according to an RFBM mask. XRSTOR/FXRSTOR reset selected components to architectural initial state and then conditionally restore from memory based on `xstate_bv`.
- Dirty helpers are used for complex x87/MXCSR save-restore and for helper calculations such as `amd64g_calculate_mmx_psadbw`. Their memory and guest-state effects are annotated with `mFx`, `mAddr`, `mSize`, and `fxState`.

## Dependencies

- Core IR construction APIs and globals from earlier in the file: `newTemp`, `assign`, `stmt`, `mkexpr`, `mkU*`, `binop`, `unop`, `triop`, `loadLE`, `storeLE`, `narrowTo`, `widenUto64`, `widenSto64`, `szToITy`, and `guest_RIP_curr_instr`.
- Prefix and ModRM helpers from earlier chunks: `have66noF2noF3`, `haveF2no66noF3`, `haveF3no66noF2`, `haveNo66noF2noF3`, `haveLOCK`, `haveF2orF3`, `gregOfRexRM`, `eregOfRexRM`, `gregLO3ofRM`, `eregLO3ofRM`, and `epartIsReg`.
- Addressing and ABI helpers: `disAMode`, `handleAddrOverrides`, `make_redzone_AbiHint`, `jmp_treg`, and `VexAbiInfo` fields for red-zone size and misalignment signal choice.
- Guest-state offsets and condition-code constants: `OFFB_CC_*`, `OFFB_RIP`, `OFFB_SSEROUND`, `OFFB_FTOP`, `OFFB_FPREGS`, `OFFB_FPTAGS`, `OFFB_FPROUND`, `OFFB_FC3210`, `AMD64G_CC_*`, and `AMD64Cond*`.
- VEX IR operation coverage is central. The chunk depends on many scalar, vector, conversion, lane extraction, lane insertion, compare, arithmetic, shift, CAS, guarded-load/store, and dirty-helper IR operations being available and type-correct.
- External helper functions declared elsewhere include `amd64g_create_mxcsr`, `amd64g_check_ldmxcsr`, `amd64g_dirtyhelper_XSAVE_COMPONENT_0`, `amd64g_dirtyhelper_XSAVE_COMPONENT_1_EXCLUDING_XMMREGS`, `amd64g_dirtyhelper_XRSTOR_COMPONENT_0`, `amd64g_dirtyhelper_XRSTOR_COMPONENT_1_EXCLUDING_XMMREGS`, and `amd64g_calculate_mmx_psadbw`.
- Later and earlier chunks provide callers into these helpers, the beginning of `dis_MMX`, the end of `dis_ESC_0F__SSE2`, and AVX/SSE3/SSE4 decoders that reuse many math helpers defined here.

## Risks And Invariants

- Instruction length accounting is fragile. Many paths return `delta + 1`, `delta + alen`, or consume an immediate byte after `disAMode`; an off-by-one changes the next decoded instruction.
- Prefix and size checks are part of the ISA contract. The decoder intentionally accepts some redundant REX.W encodings and rejects or falls through on others; simplifying these checks can break real binaries or invalid-instruction behavior.
- Register vs memory semantics differ for several SSE scalar moves. For example `MOVSS/MOVSD` may preserve upper lanes for register sources but zero them for memory sources; aligned moves must fault before memory access if misaligned.
- Flag behavior is hand-modelled in several places. `BT` deliberately preserves OSZAP based on observed Skylake behavior while updating C; `BSF/BSR` force undefined flags to zero and preserve destination on zero source; COMI/UCOMI writes only the relevant condition bits. These are easy to regress.
- LOCK handling must remain constrained to memory destinations. Some helpers reject F2/F3 unless paired with LOCK for specific atomic forms; `can_be_used_with_LOCK_prefix` duplicates ISA validation logic for broader decoder use.
- `dis_bt_G_E`'s stack scratch slot relies on `vbi->guest_stack_redzone_size == 128` and restores RSP on all register-destination paths. Any added side exit between adjustment and restore would be risky.
- XSAVE/XRSTOR support is intentionally incomplete: the simulated XCR0 is assumed to be `7`, compacted XSAVE is rejected, and FPU IP/DP details are described as approximated. Changes must preserve the documented "good enough" limitations.
- Rounding mode handling has known approximations. Several vector FP helpers use `get_FAKE_roundingmode()` with `XXXROUNDINGFIXME` comments, while scalar and conversion paths often use `get_sse_roundingmode()`.
- Dirty-helper annotations matter for Memcheck and optimization correctness. Incorrect memory/state effect declarations can hide undefinedness flow or reorder guest-state interactions.
- The chunk contains comments noting missing test cases or fallthroughs for some register forms (`MOVSS` store reg-reg, `MOVQ` XMM reg form, etc.). Those are unresolved behavior surfaces, not accidental omissions.

## Unresolved Cross-Chunk References

- The chunk begins inside `dis_MMX`; the opcode switch setup and earlier MMX cases are in the previous chunk. The visible first line is a continuation of a prior case.
- `dis_ESC_0F__SSE2` continues past line 15069. The visible range ends inside `case 0xF5` before the register/memory operand handling for `PMADDWD` completes, and before the decoder's `decode_success` / failure labels and final return logic.
- Many helpers defined here are consumed by later SSE3, SSSE3, SSE4, and AVX decoder chunks; this report only covers definitions and uses visible in this range.
- Full opcode coverage for `dis_ESC_0F__SSE2` requires the next chunk, including opcodes after `0F F5` and any final default/failure handling.
- Earlier chunks define foundational register naming/access, prefix decoding, MMX preamble state, flag helpers, addressing helpers, and global translator state used throughout this range.
- Exact architectural behavior for helper calls such as MXCSR creation/checking, x87 component save/restore, and MMX PSADBW calculation is outside this chunk in guest helper implementations.
