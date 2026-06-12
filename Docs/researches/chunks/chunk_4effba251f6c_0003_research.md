# Chunk Research: chunk_4effba251f6c_0003

Source path: `sources/valgrind/VEX/priv/guest_x86_toIR.c`
Line range: 15271-16093

## Scope

This chunk is the final slice of the x86 instruction decoder implementation in `guest_x86_toIR.c`. It starts inside the primary opcode switch in `disInstr_X86_WRK`, covering the tail of group opcode dispatch for `F7`, `FE`, and `FF`, the complete `0F` two-byte opcode escape handled in this slice, common decode success/failure exits, and the public top-level wrapper `disInstr_X86`.

The code is not a standalone subsystem: it relies on prefix parsing, primary opcode selection, local variables, `DIP`/`DIS` macros, and the beginning of `disInstr_X86_WRK` from earlier chunks. This chunk closes the function and undefines those macros before defining the exported single-instruction translator entry point.

## APIs And Decoder Surface

The externally visible API in this chunk is:

- `DisResult disInstr_X86(IRSB* irsb_IN, const UChar* guest_code_IN, Long delta, Addr guest_IP, VexArch guest_arch, const VexArchInfo* archinfo, const VexAbiInfo* abiinfo, VexEndness host_endness_IN, Bool sigill_diag_IN)`.

`disInstr_X86` initializes file-global decoder state, calls the internal worker `disInstr_X86_WRK`, then verifies the worker's `expect_CAS` result against actual `Ist_CAS` statements added to the input IRSB.

The internal decoder surface visible in this chunk handles these primary opcode and two-byte opcode families:

- Primary `0xF7` continuation via `dis_Grp3(..., sz, ...)`, for non-byte group-3 operations begun immediately before this range.
- Primary `0xFE` via `dis_Grp4`, handling byte inc/dec group extensions.
- Primary `0xFF` via `dis_Grp5`, handling `Ev` group-5 extensions, including possible control-flow changes through `dres`.
- `0F BA` group 8 immediate bit-test operations via `dis_Grp8_Imm`.
- `0F BC/BD` `BSF` and `BSR` via `dis_bs_E_G`.
- `0F C8..CF` `BSWAP` for `EAX..EDI`, including the documented local behavior that 16-bit `bswapw` writes zero despite architectural undefinedness.
- `0F A3/B3/AB/BB` `BT`, `BTR`, `BTS`, and `BTC` via `dis_bt_G_E`.
- `0F 40..4F` `CMOVcc` via `dis_cmov_E_G`.
- `0F B0/B1` `CMPXCHG` via `dis_cmpxchg_G_E`.
- `0F C7 /1` `CMPXCHG8B`, implemented inline using a double-width compare-and-swap IR statement.
- `0F A2` `CPUID`, implemented as a dirty helper selected from `archinfo->hwcaps`.
- `0F B6/B7/BE/BF` `MOVZX` and `MOVSX` via `dis_movx_E_G`.
- `0F AF` two-operand `IMUL` via `dis_mul_E_G`.
- `0F 1F` memory-form NOP.
- `0F 80..8F` near conditional jumps via `jcc_01`.
- `0F 31` `RDTSC`, implemented through `x86g_dirtyhelper_RDTSC`.
- `0F A0/A1/A8/A9` push/pop for `%fs` and `%gs`.
- `0F 90..9F` `SETcc`, implemented inline using `mk_x86g_calculate_condition`.
- `0F A4/A5/AC/AD` `SHLD`/`SHRD` via `dis_SHLRD_Gv_Ev`.
- `0F 34` `SYSENTER` via `Ijk_Sys_sysenter`.
- `0F C0/C1` `XADD` via `dis_xadd_G_E`.
- A large MMX opcode set delegated to `dis_MMX`, plus `FEMMS`/`EMMS` through `do_EMMS_preamble`.
- `0F 01 /0` `SGDT` and `/1` `SIDT`, using `x86g_dirtyhelper_SxDT`.
- `0F 05` AMD `SYSCALL` via `Ijk_Sys_syscall`.
- `0F 0B` `UD2`, emitted as a no-decode stop at the current instruction address.

## Control Flow

The primary opcode switch reaches this chunk after prefix decoding and earlier opcode cases have already established `sz`, `sorb`, `pfx_lock`, `delta_start`, `guest_EIP_curr_instr`, and `guest_EIP_bbstart`.

Most opcode cases follow the same pattern: decode operands at the current `delta`, delegate to a helper or emit IR inline, update `delta`, emit a disassembly string through `DIP`, then `break`. Cases that detect invalid operand size, invalid ModRM form, unsupported subopcode, or failed helper decoding jump to `decode_failure`.

The `0x0F` case fetches the secondary opcode byte, increments `delta`, and enters a nested secondary switch. After a recognized secondary opcode breaks out of that nested switch, control jumps to `decode_success`. Unrecognized secondary opcodes go to `decode_failure`.

`decode_failure` emits optional diagnostic bytes when `sigill_diag` is true, writes `guest_EIP_curr_instr` to `OFFB_EIP`, emits a jump with kind `Ijk_NoDecode`, sets `dres.len = 0`, clears `*expect_CAS`, and returns immediately.

`decode_success` updates guest EIP only when `dres.whatNext == Dis_Continue`. Cases that have already ended the block, such as conditional jumps, sysenter, syscall, and UD2, leave `dres.whatNext == Dis_StopHere` and skip the normal EIP update. The final instruction length is `delta - delta_start`.

The wrapper `disInstr_X86` records the starting and ending IRSB statement counts around the worker call. It scans only newly appended statements for `Ist_CAS`. If `expect_CAS` and actual `has_CAS` disagree, it enables front-end tracing, re-disassembles the same instruction for diagnostics, prints the original statement range, and panics with a LOCK/CAS consistency error.

## State And Side Effects

The decoder mutates the global IR construction state through helpers such as `stmt`, `assign`, `putIReg`, `storeLE`, and `jmp_lit`. Visible guest-state writes include general registers, segment registers, `OFFB_EIP`, and condition-code fields `OFFB_CC_OP`, `OFFB_CC_DEP1`, `OFFB_CC_DEP2`, and `OFFB_CC_NDEP`.

`CMPXCHG8B` is the most stateful inline translation in this chunk. It requires 32-bit operand size, memory ModRM, and `/1`. It reads expected `EDX:EAX` and desired `ECX:EBX`, emits an `IRStmt_CAS` for an 8-byte little-endian memory DCAS, writes observed memory back to `EDX:EAX` on failure, preserves them on success, and updates only ZF by copying all existing eflags and replacing the Z bit. It sets `*expect_CAS = True` so the top-level wrapper can verify that a CAS statement was emitted.

Dirty helper side effects are explicit:

- `CPUID` uses `unsafeIRDirty_0_N` with guest-state effects declaring `EAX` and `ECX` modified, `EBX` and `EDX` written, then emits a memory barrier fence.
- `RDTSC` uses `unsafeIRDirty_1_N` returning an `I64`, split into `EDX:EAX`.
- `SGDT`/`SIDT` uses `unsafeIRDirty_0_N`, declares a 6-byte memory write at the decoded address, and passes the decoded address plus suboperation number.

Other state dependencies include lazy eflags calculation (`mk_x86g_calculate_eflags_all`, `mk_x86g_calculate_condition`), address decoding with segment override (`disAMode(&alen, sorb, ...)`), instruction length accounting in `delta`, and branch result state in `dres`.

## Dependencies

This chunk depends on earlier local helpers in the same file for operand decoding, IR construction, register access, condition-code calculation, address-mode decoding, and instruction-family translation. Notable same-file helpers include `getIByte`, `getUChar`, `getUDisp32`, `getSDisp8`, `lengthAMode`, `disAMode`, `epartIsReg`, `gregOfRM`, `eregOfRM`, `nameIReg`, `nameISize`, `name_X86Condcode`, `math_BSWAP`, `dis_MMX`, `dis_SHLRD_Gv_Ev`, `jcc_01`, `jmp_lit`, and all delegated `dis_*` instruction helpers listed above.

It also depends on VEX IR constructors and enums such as `IRStmt_CAS`, `mkIRCAS`, `IRStmt_Dirty`, `IRStmt_MBE`, `IRExpr_ITE`, `Iend_LE`, `Iop_CasCmpEQ32`, `Iop_64HIto32`, `Iop_64to32`, `Ifx_Modify`, `Ifx_Write`, `Ijk_NoDecode`, `Ijk_Sys_sysenter`, and `Ijk_Sys_syscall`.

The dirty helper declarations are in `guest_x86_defs.h`, and their implementations are in `guest_x86_helpers.c`: `x86g_dirtyhelper_CPUID_sse0`, `x86g_dirtyhelper_CPUID_mmxext`, `x86g_dirtyhelper_CPUID_sse1`, `x86g_dirtyhelper_CPUID_sse2`, `x86g_dirtyhelper_CPUID_sse3`, `x86g_dirtyhelper_RDTSC`, and `x86g_dirtyhelper_SxDT`.

`disInstr_X86` relies on global variables declared near the top of the file: `guest_code`, `irsb`, `host_endness`, `guest_EIP_curr_instr`, and `guest_EIP_bbstart`. The wrapper must be called with `guest_arch == VexArchX86`; it asserts this before setting those globals.

## Risks

The chunk has high decode-surface density. A small change in `delta` advancement, operand-size gating, or ModRM validation can misdecode later bytes, report wrong instruction lengths, or incorrectly fall through to success.

`CMPXCHG8B` is especially sensitive because `*expect_CAS` drives a wrapper invariant. Any edit that emits an `IRStmt_CAS` without setting `expect_CAS`, sets `expect_CAS` before a path that later succeeds without CAS, or turns a failed decode into a successful no-CAS translation will trigger the wrapper panic or hide a LOCK-prefix semantics bug.

`disInstr_X86` re-disassembles on CAS mismatch after IR has already been appended once. That path is diagnostic and ends in `vpanic`, but it deliberately mutates the same IRSB again before aborting. Any attempt to recover from this error path would need to account for duplicated statements.

System and privileged-adjacent instructions are approximated. `SYSENTER` uses a bogus next EIP of zero and relies on the scheduler to install the continuation address. `SGDT`/`SIDT` expose host descriptor-table values with pass-through semantics. These choices are visible behavioral risks for sandboxing, determinism, and guest/host abstraction.

The CPUID helper selection assumes the `archinfo->hwcaps` values fall into the explicit chain: SSE3, SSE2, SSE1, MMXEXT, or exactly zero. Other combinations panic. This is intentional in this source but is a portability risk if new x86 capability bits are introduced without updating the condition.

Several opcode cases intentionally reject forms that may be SSE or otherwise handled elsewhere, notably MMX delegation requiring `sz == 4`. This chunk therefore depends on earlier SSE prefix/opcode handling having already consumed conflicting encodings.

`UD2` is represented as `Ijk_NoDecode` after explicitly writing EIP to the current instruction. That treats an architecturally defined invalid-opcode instruction like an undecodable instruction for dispatcher purposes; downstream exception handling must preserve the intended SIGILL behavior.

## Unresolved Cross-Chunk References

- The start of `disInstr_X86_WRK`, including prefix parsing, variable initialization, opcode fetch, and many primary opcode cases, is before line 15271.
- The byte-sized `0xF6` group-3 case and the beginning of the `0xF7` group-3 case are immediately before this chunk; this range starts at the tail of the `0xF7` handling.
- All delegated helpers such as `dis_Grp3`, `dis_Grp4`, `dis_Grp5`, `dis_Grp8_Imm`, `dis_bs_E_G`, `dis_bt_G_E`, `dis_cmov_E_G`, `dis_cmpxchg_G_E`, `dis_movx_E_G`, `dis_mul_E_G`, `dis_pop_segreg`, `dis_push_segreg`, `dis_SHLRD_Gv_Ev`, `dis_xadd_G_E`, and `dis_MMX` are defined earlier in this same file.
- Macro definitions for `DIP` and `DIS` are outside this chunk; this chunk only shows their final `#undef`.
- Dirty helper declarations and implementations are outside this file chunk, in `guest_x86_defs.h` and `guest_x86_helpers.c`.
- The meaning of `expect_CAS` is documented in the comment immediately before `disInstr_X86_WRK`, outside this requested line range, and enforced in `disInstr_X86` inside this chunk.
