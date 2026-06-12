# Chunk Research: chunk_4f91a3cee0b7_0001

Source path: `sources/valgrind/VEX/priv/guest_x86_toIR.c`
Line range: 1-7878

## Scope

This chunk is the opening half of VEX's x86-to-IR translator. It includes the file-level limitations/TODOs, global translator state, guest-state offset macros, instruction-stream decoding helpers, generic IR construction helpers, lazy x86 EFLAGS machinery, ModRM/SIB addressing-mode decoding, many common integer instruction decoders, string/REP handling, x87 floating-point decoding, MMX decoding, miscellaneous bit and control-transfer helpers, segment-register moves, return handling, and the first SSE/SSE2/SSE3 helper layer. The chunk ends inside `dis_PSIGN_helper`, so SSSE3 helper coverage is incomplete.

The code in this range is not a standalone translator entry point. It defines support routines and many instruction-family decoders used by the later top-level `disInstr_X86_WRK`/`disInstr_X86` logic outside this chunk.

## APIs And Helpers Defined

- Global translation context: `host_endness`, `guest_code`, `guest_EIP_bbstart`, `guest_EIP_curr_instr`, and `irsb` are file-static globals set by the top-level decoder outside this range and read by almost every helper.
- Debug formatting macros: `DIP` emits frontend trace output through `vex_printf`; `DIS` formats disassembly fragments into caller buffers.
- Guest-state offset macros: `OFFB_*` names map `VexGuestX86State` fields for integer registers, EIP, lazy condition-code fields, x87 stack state, segment registers, descriptor tables, SSE rounding/XMM registers, emulation notes, client-request metadata, and no-redirection addresses.
- Instruction-stream helpers: `getIByte`, `getUChar`, `getUDisp16`, `getUDisp32`, `getUDisp`, `getSDisp8`, `getSDisp16`, `getSDisp`, `gregOfRM`, `eregOfRM`, and `epartIsReg` decode bytes, immediates, displacements, and ModRM fields from `guest_code`.
- IR construction wrappers: `stmt`, `newTemp`, `assign`, `storeLE`, `loadLE`, `unop`, `binop`, `triop`, `mkexpr`, `mkU8`, `mkU16`, `mkU32`, `mkU64`, `mkU`, `mkV128`, `mkSizedOp`, `mkWidenOp`, `widenUto32`, `widenSto32`, `narrowTo`, and `mkAnd1` centralize VEX IR emission and type-sensitive conversions.
- Register accessors: `getIReg`/`putIReg`, `getSReg`/`putSReg`, XMM whole-register and lane accessors, and MMX accessors map architectural operands to `IRExpr_Get`, `IRStmt_Put`, and x87/MMX register-array locations.
- Atomic memory helper: `casLE` emits an `IRStmt_CAS` and a restart side exit to `guest_EIP_curr_instr` when compare-and-swap fails. It supports 8/16/32-bit little-endian operations.
- EFLAGS helpers: `mk_x86g_calculate_eflags_all`, `mk_x86g_calculate_condition`, `mk_x86g_calculate_eflags_c`, `setFlags_DEP1_DEP2`, `setFlags_DEP1`, `setFlags_DEP1_DEP2_shift`, `setFlags_INC_DEC`, `setFlags_MUL`, `set_EFLAGS_from_value`, `codegen_SAHF`, and `codegen_LAHF` build or consume the lazy condition-code thunk.
- Addressing helpers: `sorbTxt`, `handleSegOverride`, `disAMode`, and `lengthAMode` decode IA-32 addressing forms, including SIB addressing and segment overrides.
- Integer decoder families: `dis_op2_E_G`, `dis_op2_G_E`, `dis_mov_E_G`, `dis_mov_G_E`, `dis_op_imm_A`, `dis_movx_E_G`, `codegen_div`, `dis_Grp1`, `dis_Grp2`, `dis_Grp3`, `dis_Grp4`, `dis_Grp5`, `dis_Grp8_Imm`, `dis_mul_E_G`, `dis_imul_I_E_G`, `gen_POPCOUNT`, and `gen_LZCNT`.
- Control-flow helpers: `jmp_lit`, `jmp_treg`, `jcc_01`, and `dis_ret` modify `DisResult`, write `guest_EIP`, and choose the appropriate `IRJumpKind`.
- String/REP helpers: `dis_string_op_increment`, `dis_string_op`, `dis_MOVS`, `dis_LODS`, `dis_STOS`, `dis_CMPS`, `dis_SCAS`, and `dis_REP_op`.
- x87 helpers and decoder: stack/tag accessors, `put_emwarn`, `get_FPU_sw`, arithmetic/comparison helper routines, and `dis_FPU` decode the `0xD8`-`0xDF` x87 opcode space visible in this range.
- MMX helpers and decoder: `do_MMX_preamble`, `do_EMMS_preamble`, `getMMXReg`, `putMMXReg`, `dis_MMXop_regmem_to_reg`, MMX shift helpers, and `dis_MMX`.
- Miscellaneous arithmetic/control helpers: `dis_SHLRD_Gv_Ev`, `dis_bt_G_E`, `dis_bs_E_G`, `codegen_xchg_eAX_Reg`, `dis_cmpxchg_G_E`, `dis_cmov_E_G`, `dis_xadd_G_E`, segment-register move/push/pop helpers, and `dis_ret`.
- SSE helper layer: `requiresRMode`, full/low-lane SSE floating-point helpers, integer vector helpers, comparison selector/decoder helpers, shift helpers, SSE rounding-mode accessors, vector breakup/assembly helpers, and SSSE3 helpers beginning with `dis_PMULHRSW_helper` and the first half of `dis_PSIGN_helper`.

## Control Flow

Most functions in this chunk follow a decoder-helper pattern: read bytes from `guest_code` at `delta`, decode ModRM/SIB/immediate operands, emit IR statements into global `irsb`, optionally update `DisResult`, print a disassembly trace through `DIP`, and return the advanced `delta`.

For register-vs-memory operands, helpers branch on `epartIsReg(modrm)`. Register cases use `getIReg`/`putIReg` or vector/MMX equivalents directly. Memory cases call `disAMode`, use `loadLE`/`storeLE`, and add the addressing-mode length to the returned delta. Locked memory read-modify-write instructions use `casLE` or direct `IRStmt_CAS`.

Control-transfer helpers do not return through normal fallthrough semantics. `jmp_lit`, `jmp_treg`, `jcc_01`, `dis_Grp5` call/jmp cases, `dis_REP_op`, and `dis_ret` set `dres->whatNext = Dis_StopHere`, set `dres->jk_StopHere`, and write `guest_EIP` or emit guarded exits.

Lazy EFLAGS are central to integer control flow. Arithmetic helpers usually write `CC_OP`, `CC_DEP1`, `CC_DEP2`, and `CC_NDEP` rather than materializing all flags. Consumers such as conditional jumps, conditional moves, `SAHF`/`LAHF`, rotate-through-carry, and `setFlags_INC_DEC` call helper C functions like `x86g_calculate_condition` or `x86g_calculate_eflags_c` to force just the required flag state.

REP string operations are modelled as bounded one-iteration loops. `dis_REP_op` exits to the next instruction when `ECX == 0`, decrements `ECX`, emits one string operation, then either jumps back to the same guest EIP or exits/falls to the next instruction based on a condition such as Z/NZ.

x87 decoding is a large nested switch over the primary `0xD8`-`0xDF` opcode and ModRM byte. Memory forms use `disAMode`; register forms use ModRM ranges. Many complex environment or 80-bit operations are delegated to dirty helpers that declare memory and guest-state effects explicitly.

MMX and SSE helpers are mostly table-driven by opcode-to-`IROp` switches. MMX operations first call `do_MMX_preamble` to model x87/MMX aliasing effects, except `EMMS` is handled separately by `do_EMMS_preamble`. SSE helpers in this chunk only build shared operation patterns; the opcode dispatch that calls many of them continues after the chunk.

## State And Data Effects

- IR emission state is held in global `irsb`; all `stmt` and `newTemp` calls mutate the current IRSB or its type environment.
- Guest integer and segment state is read/written via `VexGuestX86State` offsets. Sub-register writes depend on little-endian host layout.
- `guest_EIP` is updated for taken control transfers, synthetic exits, restart paths, and warning exits. Some normal decoder helpers only return length and leave final EIP advancement to top-level code outside this chunk.
- Lazy condition-code state uses `guest_CC_OP`, `guest_CC_DEP1`, `guest_CC_DEP2`, and `guest_CC_NDEP`. Integer arithmetic, comparisons, tests, shifts, rotates, bit tests, `BSF`/`BSR`, x87 `UCOMI`, `SAHF`, and `set_EFLAGS_from_value` all write this state.
- Direction, ID, and alignment-check flags are separate pseudo-registers: `DFLAG`, `IDFLAG`, and `ACFLAG`. `set_EFLAGS_from_value` updates them and can emit an AC emulation warning.
- Segment overrides call `x86g_use_seg_selector` with LDT/GDT pointers and can side-exit with `Ijk_MapFail` if translation fails.
- Memory side effects include normal little-endian loads/stores, compare-and-swap for locked operations, string memory operations, stack pushes/pops/calls/returns, MMX/SSE memory operands, x87 state save/restore, and dirty helper memory reads/writes.
- x87 state uses `FTOP`, `FPTAG[]`, `FPREG[]`, `FC3210`, and `FPROUND`. Stack underflow/overflow is approximated through tag checks that yield QNaN or mark tags rather than raising real FP exceptions.
- MMX aliases `FPREG[]` as 64-bit MMX registers and changes x87 tags/FTOP according to IA-32 MMX rules.
- SSE state uses XMM registers and `SSEROUND`; this chunk provides lane-level access and helpers for full-register, low-scalar, integer-vector, comparison, and shift transformations.
- Emulation-warning state is written through `guest_EMNOTE`, with exits of kind `Ijk_EmWarn` for unsupported/approximated behavior such as some FPU control-word and AC-flag cases.

## Dependencies

- VEX core IR APIs and types from `libvex_basictypes.h`, `libvex_ir.h`, `libvex.h`, `main_util.h`, `main_globals.h`, and `guest_generic_bb_to_IR.h`.
- x86 guest-state layout and helper declarations from `libvex_guest_x86.h` and `guest_x86_defs.h`.
- Generic x87/SSE helpers from `guest_generic_x87.h` and the included `guest_generic_sse.h`.
- External clean/dirty helpers referenced by generated IR include `x86g_calculate_eflags_all`, `x86g_calculate_condition`, `x86g_calculate_eflags_c`, `x86g_use_seg_selector`, `x86g_calculate_RCL`, `x86g_calculate_RCR`, x87 environment/save/restore helpers, F80 load/store helpers, FPU control-word helpers, `x86g_calculate_FXAM`, `x86amd64g_calculate_FXTRACT`, MMX helper functions such as `x86g_calculate_mmx_pmaddwd` and `x86g_calculate_mmx_psadbw`, and numerous IR primitive operations.
- `DisResult`, `IRJumpKind`, `VexAbiInfo`, `VexGuestX86State`, `X86Condcode`, `X86G_CC_*`, `X86G_FC_*`, and `EmWarn_*` definitions are outside this chunk.
- The top-level decoder outside this range is responsible for initializing the globals, parsing prefixes, selecting these helpers, validating lock-prefix legality for many opcodes, setting final instruction lengths, and exposing the public translator entry point.

## Risks And Invariants

- This module is intentionally global-state driven and the file comment says it is not thread-safe. Any concurrent translation using the same process-global variables would corrupt decode state.
- Host endianness is asserted to be little-endian for sub-register and XMM lane offsets. Porting this translator to a big-endian host requires more than mechanical changes.
- `casLE` restarts failed locked operations with `Ijk_Boring`; the file-level comment says this should ideally be `Ijk_NoRedir`, so redirection during retry is a known semantic risk.
- Lazy flags are type-sensitive and order-sensitive. Helpers such as `setFlags_INC_DEC`, `helper_ADC`, and `helper_SBB` must compute old carry before overwriting the thunk fields.
- Many undefined or partially defined x86 flag results are forced to zero. This is a deliberate simplification but can differ from hardware for programs that observe undefined flags.
- x87 behavior is approximate by design: all arithmetic is represented as 64-bit, many operations use fake round-to-nearest rounding, FP exceptions are mostly omitted, C1/A/S flag details are often forced or ignored, and stack errors become QNaNs/tag changes rather than precise exceptions.
- Dirty helpers must accurately declare memory and guest-state effects. Wrong `mFx`, `mSize`, or `fxState` metadata can break optimization, instrumentation, or definedness tracking.
- Segment override translation can side-exit on map failure; callers must pass the correct `guest_EIP_curr_instr` and preserve the virtual-address expression's type.
- `dis_bt_G_E` uses the guest stack as a temporary for register destinations and assumes `vbi->guest_stack_redzone_size == 0`; using this path under a nonzero red zone would violate its assertion.
- Instruction length accounting is split across helper return values and caller knowledge. Any mismatch between `disAMode`/`lengthAMode`, immediate sizes, and top-level prefix handling can desynchronize decoding.
- The chunk contains many duplicated-looking opcode cases and comments documenting uncertainty. Changes should be validated with targeted instruction tests, especially locked RMW, REP, x87 comparisons/control words, MMX/x87 aliasing, and low-lane SSE operations.
- The requested line range cuts `dis_PSIGN_helper` after its initial assignments, so any report on SSSE3 helper correctness from this chunk alone is necessarily incomplete.

## Unresolved Cross-Chunk References

- `disInstr_X86_WRK` and public `disInstr_X86` are outside this chunk; they connect prefix decoding, opcode dispatch, these helper functions, final EIP advancement, decode failure handling, and exported translator behavior.
- The second half of `guest_x86_toIR.c` contains the remainder of `dis_PSIGN_helper`, later SSSE3/SSE4 helpers, alignment checks, lock-prefix validation, BSWAP, blend/PTEST helpers, and the large single-instruction dispatch switch.
- Exact semantics of helper C calls such as `x86g_use_seg_selector`, x87 environment helpers, F80 conversion helpers, and MMX helper routines require definitions in other VEX source files.
- `guest_generic_sse.h` is included in this chunk but not expanded here; helper macros or inline routines from that header affect SSE decoding behavior.
- Public type and constant definitions for condition codes, guest state layout, dirty-call metadata, and VEX IR operations are in headers and source files outside this chunk.
- Final validation of opcode coverage and prefix legality depends on the later dispatcher, so this chunk alone cannot prove which helper paths are reachable for each byte sequence.
