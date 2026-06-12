# Chunk Research: chunk_e2f98c08da91_0002

Source path: `sources/valgrind/VEX/priv/guest_x86_toIR.c`  
Line range: 7879-15270

## Scope

This chunk covers a large middle slice of the 32-bit x86-to-VEX IR decoder. It begins inside the tail of `dis_PSIGN_helper`, includes helper functions for SSSE3/SSE4 and LOCK-prefix validation, then enters `disInstr_X86_WRK`, the main single-instruction decoder. The range runs through special Valgrind pseudo-instructions, prefix parsing, SSE/MMXEXT/SSE2/SSE3/SSSE3/SSE4 opcode handling, and the first large part of the baseline one-byte opcode switch. It ends inside `case 0xF7` for Grp3 `Ev`.

The chunk is executable translator code, not generated data. Its primary output is IR appended to the global `irsb`, plus an updated `DisResult` describing whether decoding continues or stops at a control-flow boundary.

## APIs And Entry Points

- `dis_PABS_helper(IRExpr* aax, Int laneszB)`: builds 64-bit lane-wise absolute value IR for SSSE3 `PABS{B,W,D}` using lane sizes 1, 2, or 4 bytes.
- `dis_PALIGNR_XMM_helper(IRTemp hi64, IRTemp lo64, Int byteShift)`: combines two 64-bit halves for XMM `PALIGNR` sub-byte ranges.
- `gen_SEGV_if_not_16_aligned(IRTemp effective_addr)`: emits an `IRStmt_Exit` to `Ijk_SigSEGV` and restarts the current instruction if an effective address is not 16-byte aligned.
- `can_be_used_with_LOCK_prefix(const UChar* opc)`: validates whether the current opcode and ModRM form may legally use `LOCK` when the destination is memory.
- `math_BSWAP(IRTemp t1, IRType ty)`: emits byte-swap IR for 16-bit and 32-bit values, used by `MOVBE` in this chunk and by later baseline `BSWAP`.
- `decode_sse4_blend_imm(...)` and `decode_sse4_blend(...)`: shared decoders for SSE4 immediate and XMM0-controlled blend instructions.
- `finish_xTESTy(IRTemp andV, IRTemp andnV)` and `dis_xTESTy_128(...)`: implement SSE4 `PTEST` flag updates.
- `disInstr_X86_WRK(Bool* expect_CAS, Long delta64, const VexArchInfo* archinfo, const VexAbiInfo* vbi, Bool sigill_diag)`: main decoder body for one instruction. This chunk contains its prologue and most of its SSE and baseline dispatch, but not the function end.

These functions rely on file-local IR construction APIs defined before this chunk: `newTemp`, `assign`, `stmt`, `loadLE`, `storeLE`, `putIReg`, `getIReg`, `putXMMReg`, `getXMMReg`, `disAMode`, `jmp_lit`, `jmp_treg`, and flag helpers.

## Control Flow

`disInstr_X86_WRK` initializes local decode state, validates that `guest_EIP_bbstart + delta` matches `guest_EIP_curr_instr`, and then follows a layered decode pipeline:

1. Detects Valgrind "Special" 14-byte instruction sequences after a 12-byte `roll %edi` preamble. Recognized forms implement client requests, `guest_NRADDR` reads, no-redirection calls, and IR injection.
2. Recognizes special NOP forms before normal prefix handling, including JVM multi-segment `nop`, binutils padded `nopw`, CS-prefixed `leal %esi,%esi` NOP variants, and CET-compatible `0F 19/1C/1D/1E/1F` NOP forms with arbitrary prefix/address forms.
3. Parses a bounded set of prefixes: operand-size override `0x66`, LOCK `0xF0`, and segment overrides except CS, which is only accepted for branch hints. `F2` and `F3` are intentionally left for instruction-specific decoders.
4. If `LOCK` was seen, calls `can_be_used_with_LOCK_prefix`; invalid LOCK usage forces decode failure and clears `expect_CAS`.
5. Runs hardware-capability-gated SSE-family decoders. Baseline no-SSE CPUs skip to `after_sse_decoders`; MMXEXT-only CPUs decode a smaller integer SSE1 subset and then skip; SSE2 and SSE3 sections are gated by `archinfo->hwcaps`.
6. Uses ordered `if` cascades for SSE, SSE2, SSE3, SSSE3, and SSE4. Successful matches emit IR and jump to `decode_success`; unsupported operand forms fall through toward later sections or failure.
7. At `after_sse_decoders`, handles address-size override oddities, then decodes one-byte baseline opcodes in a large `switch`.

Within the baseline switch in this slice, control-flow instructions can end the block by setting `dres.whatNext = Dis_StopHere` through `jmp_lit`, `jmp_treg`, or `jcc_01`. Examples include `RET`, `IRET`, `CALL`, short/near jumps, conditional jumps, `INT`, system-call interrupts, `REP NOP`/`PAUSE`, and memory `XCHG` using CAS. Other instructions emit state changes and break back to the common decode-success tail outside this chunk.

## State

This chunk reads and writes guest state via VEX guest offsets and helper accessors:

- Integer registers, segment registers, XMM registers, MMX registers, EIP, ESP/stack memory, and EFLAGS-derived state (`OFFB_CC_OP`, `OFFB_CC_DEP1`, `OFFB_CC_DEP2`, `OFFB_CC_NDEP`, `OFFB_DFLAG`, `OFFB_IDFLAG`, `OFFB_ACFLAG`).
- SSE state through XMM lanes and `OFFB_SSEROUND`; `LDMXCSR` and `STMXCSR` translate between native MXCSR and the internal rounding-mode field via helpers.
- x87/MMX/SSE aggregate state for `FXSAVE`/`FXRSTOR` through dirty helpers with explicit memory effects and `fxState` read/write descriptors.
- Translation cache invalidation state through `OFFB_CMSTART` and `OFFB_CMLEN` for IR injection and `CLFLUSH`.
- Decoder-local state: `delta`, `delta_start`, `sz`, `sorb`, `pfx_lock`, `n_prefixes`, `insn`, temporary IR temps, and `expect_CAS`.

Memory effects include normal guest loads/stores, stack pushes/pops, string operations delegated to helpers, non-temporal moves treated as ordinary stores/loads, masked stores (`MASKMOVQ`, `MASKMOVDQU`), and dirty I/O port helpers for `IN`/`OUT`.

## Dependencies

The chunk depends heavily on earlier helper definitions in this file:

- ModRM/addressing utilities: `gregOfRM`, `eregOfRM`, `epartIsReg`, `lengthAMode`, `disAMode`, `handleSegOverride`.
- Register and lane accessors for integer, segment, MMX, and XMM state.
- Flag calculation and update helpers: `mk_x86g_calculate_eflags_all`, `mk_x86g_calculate_condition`, `setFlags_INC_DEC`, `set_EFLAGS_from_value`, and many arithmetic group decoders.
- SIMD helpers and math builders such as `dis_SSE_E_to_G_all`, `dis_SSEint_E_to_G`, `dis_MMXop_regmem_to_reg`, `dis_SSE_shiftE_imm`, `dis_SSE_shiftG_byE`, `dis_PMULHRSW_helper`, `dis_PSIGN_helper`, `math_MPSADBW_128`, `math_BLEND*`, `math_PBLEND*`, `gen_POPCOUNT`, and `gen_LZCNT`.
- Dirty and clean helper C functions from the x86 guest helper layer, including `x86g_dirtyhelper_FXSAVE`, `x86g_dirtyhelper_FXRSTOR`, `x86g_check_ldmxcsr`, `x86g_create_mxcsr`, arithmetic decimal helpers, I/O helpers, `x86g_calculate_mmx_pmaddwd`, and `x86g_calculate_mmx_psadbw`.
- Architecture capability flags from `VexArchInfo`: `VEX_HWCAPS_X86_MMXEXT`, `VEX_HWCAPS_X86_SSE2`, `VEX_HWCAPS_X86_SSE3`, and `VEX_HWCAPS_X86_LZCNT`.

The surrounding function epilogue, `decode_success`/`decode_failure` labels, final EIP update, and outer retry logic for LOCK-prefixed instructions are outside this chunk.

## Instruction Coverage

The SIMD decoder in this range covers:

- SSE1 scalar and packed single-precision arithmetic, compares, conversions, moves, shuffles, mask extraction, reciprocal/sqrt estimates, MXCSR load/store, prefetches, fences, and MMXEXT packed integer operations.
- SSE2 packed/scalar double arithmetic, conversions among integer/single/double/MMX/XMM forms, aligned/unaligned moves, `MOVD/MOVQ`, non-temporal stores, `MASKMOVDQU`, integer packed arithmetic/comparisons/unpacks/shifts, `CLFLUSH`, and MMX-class `PADDQ/PSUBQ/PMULUDQ`.
- SSE3 duplicate, horizontal add/sub, add-sub, and `LDDQU` instructions.
- SSSE3 `PMADDUBSW`, horizontal packed add/sub, `PMULHRSW`, `PSIGN*`, `PABS*`, `PALIGNR`, `PSHUFB`, and `MOVBE`.
- SSE4 `PTEST`, `MOVNTDQA`, `PEXTRD`, `PINSRD`, `MPSADBW`, blend variants, `PCMPEQQ`, `PACKUSDW`, signed/unsigned min/max, `PMULLD`, `ROUNDSS/ROUNDSD`, `POPCNT`, and capability-gated `LZCNT`.

The baseline switch portion in this range covers control flow, decimal adjust instructions, sign/width conversion, FPU dispatch, INC/DEC, interrupts/syscalls, jumps/loops, `IMUL`, many `MOV` forms, immediate and register/memory arithmetic/logical operations, stack operations, string ops with and without REP/REPE/REPNE, direction/carry flag manipulation, `SALC`, `XCHG`, `XLAT`, `IN`/`OUT`, Grp1, Grp2, and the start of Grp3.

## Risks

- The chunk starts and ends mid-function. Reading it alone hides the start of `dis_PSIGN_helper`, the end of `case 0xF7`, and the common success/failure cleanup in `disInstr_X86_WRK`.
- Prefix handling is order-sensitive. `0x66` changes `sz`, while `F2/F3` remain in `insn[]` for SSE/scalar and REP handling; moving cases can change decode precedence.
- `LOCK` handling depends on `expect_CAS` matching actual generated IRCAS statements. Memory `XCHG` sets `expect_CAS` even without an explicit LOCK prefix.
- Alignment behavior is instruction-specific. Several 128-bit memory forms call `gen_SEGV_if_not_16_aligned`, while unaligned forms intentionally do not. Some SSE4 min/max comments explicitly note missing alignment checks.
- Some reg-reg forms deliberately fall through because no test case or no valid encoding is expected. Treating every fallthrough as accidental would be risky.
- Many floating operations use `get_FAKE_roundingmode()` with `XXXROUNDINGFIXME` comments, so exact rounding-mode fidelity is known to be imperfect in those paths.
- `FXSAVE`/`FXRSTOR`, I/O port instructions, MXCSR conversion, decimal adjust, and some SIMD reductions depend on C helpers. Incorrect effect descriptors can break instrumentation or definedness tracking.
- Several translations are intentionally "poor" or "less than ideal" for performance but semantically acceptable; optimizing them requires backend IR-op availability awareness.
- Segment override support is partial. CS is accepted only as branch hint in prefix parsing, and string ops reject segment overrides in some paths to avoid helper assertions.

## Unresolved Cross-Chunk References

- Lines before 7879 contain the start of `dis_PSIGN_helper`, including local declarations and the `laneszB` switch used by the first visible statements.
- Earlier chunks define most helper APIs used here, including address decoding, flag helpers, group decoders, MMX/SSE shared decoders, string-operation helpers, and the `decode_success`/`decode_failure` labels targeted by this slice.
- Lines after 15270 contain the remainder of Grp3 `Ev`, subsequent baseline opcode cases, and the final return behavior of `disInstr_X86_WRK`.
- The outer public decoder that calls `disInstr_X86_WRK` and checks `expect_CAS` is outside this range.
- SSE4 helper math functions passed into the blend and MPSADBW paths are referenced here but implemented outside this chunk.
