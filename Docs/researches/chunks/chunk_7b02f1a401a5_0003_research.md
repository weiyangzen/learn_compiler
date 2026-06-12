# Chunk Research: chunk_7b02f1a401a5_0003

Source: `sources/valgrind/VEX/priv/guest_amd64_toIR.c`  
Line range: 15070-22333

## Scope

This chunk begins inside the tail of `dis_ESC_0F__SSE2` and then covers complete top-level decoders and helpers for SSE3, SSSE3, SSE4, much of the one-byte AMD64 opcode decoder `dis_ESC_NONE`, `math_BSWAP`, and the beginning of the two-byte `0F` opcode decoder `dis_ESC_0F`. The chunk ends mid-case in `dis_ESC_0F`, during the setup and flag-update part of the `0F C7 /1` CMPXCHG8B/CMPXCHG16B translation.

## APIs and Entry Points

- `dis_ESC_0F__SSE3(Bool* decode_OK, const VexAbiInfo* vbi, Prefix pfx, Int sz, Long deltaIN)` decodes SSE3 legacy `0F` opcodes such as `movsldup`, `movshdup`, `movddup`, `haddps/pd`, `hsubps/pd`, `addsubps/pd`, and `lddqu`.
- `dis_ESC_0F38__SupSSE3(...)` handles SSSE3 `0F 38` opcodes, including `pshufb`, horizontal add/sub families, `pmaddubsw`, `psign*`, `pmulhrsw`, and `pabs*`, with both XMM and MMX variants.
- `dis_ESC_0F3A__SupSSE3(...)` handles SSSE3 `0F 3A` immediate opcodes, notably `palignr` for XMM and MMX.
- `dis_ESC_0F__SSE4(...)` handles selected prefixed `0F` opcodes for POPCNT/TZCNT/LZCNT, gated by prefix, operand size, and `archinfo->hwcaps`.
- `dis_ESC_0F38__SSE4(...)` handles SSE4 `0F 38` opcodes, including blend/test, sign/zero-extension moves, vector min/max/multiply/pack, `phminposuw`, AES, and CRC32.
- `dis_ESC_0F3A__SSE4(...)` handles SSE4 `0F 3A` immediate opcodes: rounding, explicit blends, extract/insert, dot product, `mpsadbw`, `pclmulqdq`, string comparison instructions, and `aeskeygenassist`.
- `dis_ESC_NONE(DisResult* dres, Bool* expect_CAS, const VexArchInfo* archinfo, const VexAbiInfo* vbi, Prefix pfx, Int sz, Long deltaIN)` is the main one-byte opcode decoder for many integer, control-flow, string, stack, flag, I/O, x87, and TSX-like instructions.
- `math_BSWAP(IRTemp t1, IRType ty)` builds IR for byte-swap on 16/32/64-bit integer values.
- `dis_ESC_0F(...)` begins the two-byte opcode decoder, covering system-ish opcodes, timing/CPUID helpers, NOP/CET/MPX placeholders, conditional moves/jumps/sets, bit operations, shifts, sign/zero extension, XADD, CMPXCHG, and the start of CMPXCHG8B/16B.

## Local Helper APIs

- SSE3 helpers:
  - `dis_MOVDDUP_128`, `dis_MOVDDUP_256`
  - `dis_MOVSxDUP_128`, `dis_MOVSxDUP_256`
  - `math_HADDPS_128`, `math_HADDPD_128`
- SSSE3 helpers:
  - `math_PSHUFB_XMM`, `math_PSHUFB_YMM`
  - `dis_PHADD_128`, `dis_PHADD_256`
  - `math_PMADDUBSW_128`, `math_PMADDUBSW_256`
- SSE4/AVX helper set visible here:
  - `math_PBLENDVB_256`, `dis_VBLENDV_128`, `dis_VBLENDV_256`
  - `finish_xTESTy`, `dis_xTESTy_128`, `dis_xTESTy_256`
  - `dis_VCVTPH2PS`
  - many `dis_PMOV...` sign/zero extension helpers for byte/word/dword to wider lanes
  - `dis_PHMINPOSUW_128`
  - `dis_AESx`, `dis_AESKEYGENASSIST`
  - `dis_PEXTRW`, `dis_PEXTRD`, `dis_PEXTRQ`, `dis_PEXTRB_128_GtoE`, `dis_EXTRACTPS`
  - `math_CTZ32`, `dis_PCMPISTRI_3A`, `dis_PCMPxSTRx`
  - `math_PINSRB_128`, `math_PINSRD_128`, `math_PINSRQ_128`, `math_INSERTPS`
  - `math_DPPD_128`, `math_DPPS_128`, `math_PCLMULQDQ`

These helpers are all static and build VEX IR directly through `newTemp`, `assign`, `mkexpr`, `binop`, `triop`, `loadLE`, `storeLE`, guest register accessors, and dirty/clean helper calls.

## Control Flow

The top-level decoders follow a common pattern: initialize `*decode_OK = False`, read an opcode byte from `deltaIN`, increment `delta`, switch on `opc`, validate prefixes and operand size, then either generate IR and jump to `decode_success` or fall through to failure. Failures generally return `deltaIN`, allowing a higher-level dispatcher to try a different extension decoder.

The vector decoders split ModRM handling into register and memory paths. Register paths read XMM/YMM/MMX or integer registers via `eregOfRexRM`, `gregOfRexRM`, and related helpers, while memory paths call `disAMode`, sometimes with an `xtra` immediate-byte count, then `loadLE`/`storeLE`. Many legacy SSE memory paths call `gen_SIGNAL_if_not_16_aligned`; AVX forms often skip legacy alignment traps and zero the high YMM lane through `putYMMRegLoAndZU`.

`dis_ESC_NONE` is mostly direct-return, not `decode_OK` based. Each successful case returns the advanced `delta`; `decode_failure` returns `deltaIN`. Cases that terminate a basic block update `dres` with `jmp_lit`, `jmp_treg`, `jcc_01`, `dis_ret`, or `dis_REP_op`, and assert `Dis_StopHere`.

`dis_ESC_0F` starts with ordinary integer/system two-byte opcodes. Some opcodes fall through intentionally into later extension decoders outside this chunk. For example, `F3 0F BC` and `F3 0F BD` become TZCNT/LZCNT only when BMI/LZCNT capability is present, so this function breaks out to allow `dis_ESC_0F__SSE4` to decode them.

## State and Side Effects

- Guest SIMD state is read and written through XMM/YMM/MMX helpers. AVX 128-bit destinations usually zero-upper with `putYMMRegLoAndZU`; full 256-bit helpers use `putYMMReg`.
- Integer register state is accessed through `getIReg*`, `putIReg*`, `getIRegE/G`, `putIRegE/G`, and REX-aware helpers.
- Flags are represented via the AMD64 condition-code thunk fields `OFFB_CC_OP`, `OFFB_CC_DEP1`, `OFFB_CC_DEP2`, and `OFFB_CC_NDEP`. POPCNT/TZCNT/LZCNT, PTEST/VTEST, string comparisons, flag push/pop, CMC/CLC/STC, XTEST, and CMPXCHG8B/16B all explicitly update these fields.
- Direction, ID, and AC flags use separate guest-state fields `OFFB_DFLAG`, `OFFB_IDFLAG`, and `OFFB_ACFLAG`, notably in PUSHF/POPF/IRET and CLD/STD.
- Stack instructions update `RSP` before or after memory operations according to AMD64 semantics. The `push %rsp` path captures the old register value before decrementing RSP; `pop m64` increments RSP before computing the destination effective address.
- Memory-side atomicity is represented with `casLE` for XCHG memory and `IRStmt_CAS` for CMPXCHG8B/16B; these paths set `*expect_CAS = True`.
- Dirty helpers model privileged/host-dependent or hard-to-express operations: AES, AESKEYGENASSIST, PCMPxSTRx, CRC32, port I/O, CPUID, RDTSC/RDTSCP, SGDT/SIDT, and PHMINPOSUW.
- System/control-flow instructions update `guest_RIP_next_mustcheck` and `guest_RIP_next_assumed` where precise next-RIP state matters, such as `syscall` and the `xbegin` emulation.

## Dependencies

This chunk depends heavily on earlier file-local infrastructure:

- Prefix predicates and REX/VEX readers: `have66noF2noF3`, `haveF2no66noF3`, `haveF3no66noF2`, `haveF2orF3`, `haveLOCK`, `getRexW`, `getVexNvvvv`, `getVexL`, etc.
- Address decoding and disassembly text: `disAMode`, `lengthAMode`, `segRegTxt`, `clearSegBits`, `DIP`.
- Register accessors and lane helpers for integer, MMX, XMM, and YMM state.
- Vector decomposition/recomposition helpers: `breakupV128to32s`, `breakupV128to64s`, `breakupV256toV128s`, `breakupV256to64s`, `mkV128from32s`, and related constructors.
- Existing math helpers outside the chunk: `math_ADDSUBPD_128`, `math_ADDSUBPS_128`, `math_PALIGNR_XMM`, `math_PABS_XMM/MMX`, `math_PBLENDVB_128`, `math_BLENDPS_128`, `math_BLENDPD_128`, `math_PBLENDW_128`, `math_PMULDQ_128`, `math_MPSADBW_128`, and others.
- Dirty helper symbols in the AMD64 guest helper layer, such as `amd64g_dirtyhelper_AES`, `amd64g_dirtyhelper_PCMPxSTRx`, `amd64g_calc_crc32*`, `amd64g_dirtyhelper_CPUID_*`, and `amd64g_dirtyhelper_RDTSC/RDTSCP`.
- Architecture feature bits in `archinfo->hwcaps`, especially BMI, LZCNT, AVX, AVX2, CX16, RDTSCP, F16C, RDRAND, RDSEED.

## Instruction Coverage Highlights

- Tail of SSE2 in this chunk finishes `psadbw`, `maskmovq/maskmovdqu`, packed subtract/add byte/word/dword/qword cases.
- SSE3 handles duplicate moves, horizontal floating add/sub, add-sub alternation, and unaligned load `lddqu`.
- SSSE3 covers byte shuffle, horizontal packed integer operations, multiply-add unsigned/signed bytes, sign control, high-rounding multiply, absolute value, and `palignr`.
- SSE4 `0F` covers POPCNT plus capability-gated TZCNT/LZCNT.
- SSE4 `0F38` covers blends, PTEST, packed sign/zero extension moves, PMULDQ, PCMPEQQ/PCMPGTQ, MOVNTDQA, PACKUSDW, signed/unsigned min/max families, PMULLD, PHMINPOSUW, AES round/imc instructions, and CRC32.
- SSE4 `0F3A` covers round/blend/extract/insert/dot-product/string/AES-keygen immediate forms and PCLMULQDQ.
- `dis_ESC_NONE` covers one-byte arithmetic, compare/test, push/pop, sign-extension, conditional jumps, group opcodes, xchg, mov, segment move, lea, nop/pause, stack frame ops, interrupts, string ops with REP/REPE/REPNE, immediate moves, shifts, returns, TSX stubs, x87 dispatch, loops, port I/O, direct calls/jumps, flag manipulation, and group 3/4/5 dispatch.
- `dis_ESC_0F` begins two-byte system and integer opcode handling: SGDT/SIDT, XGETBV, XEND/XTEST stubs, RDTSCP, SYSCALL, UD2, prefetch, CET NOPs, RDTSC, CMOVcc, Jcc near, SETcc, MPX placeholders, CPUID, BT/BTS/BTR/BTC, SHLD/SHRD, IMUL, CMPXCHG, MOVZX/MOVSX, XADD, and partial CMPXCHG8B/16B.

## Risks and Edge Cases

- Several comments explicitly flag incomplete or questionable behavior: PCMPEQQ/PCMPGTQ and some min/max translations say memory alignment checks are missing; AES memory alignment is questioned; `VCVTPH2PS` says alignment is uncertain.
- Floating horizontal and dot-product math uses `get_FAKE_roundingmode()` in several helpers with `XXXROUNDINGFIXME`, so precise IEEE rounding behavior may be approximate.
- AES and PCMPxSTRx use dirty-helper kludges because VEX helpers cannot pass V128 values by value. Memory operands are copied into pseudo-register `XMM16`/`OFFB_YMM16`; correctness depends on helper-side interpretation and fx-state declarations.
- `dis_PCMPISTRI_3A` includes a FIXME about whether `regNoL == 16` is correct.
- `dis_PCMPxSTRx` supports only whitelisted immediate modes and returns failure for unverified modes.
- CPUID selection is intentionally approximate and tied to `archinfo->hwcaps`, with comments noting it should depend on VEX capabilities rather than the underlying CPU.
- TSX support is deliberately hacky: `xbegin` always aborts, `xabort` is effectively a no-op because no transaction is in progress, `xend` raises a fault, and `xtest` reports no transaction.
- IRET is described as extremely limited and ignores CS/SS.
- Some prefix handling is subtle: XACQUIRE/XRELEASE are allowed only for certain memory+LOCK forms; some cases delegate prefix validation to sub-decoders. This creates cross-function correctness dependencies.
- The line-range boundary truncates the CMPXCHG8B/16B implementation before its final diagnostics and return path, so the complete behavior of `0F C7 /1` must be reviewed in the next chunk.

## Unresolved Cross-Chunk References

- The chunk starts after the beginning of `dis_ESC_0F__SSE2`; earlier cases, initialization, and dispatch context are outside this range.
- The final CMPXCHG8B/16B case continues after line 22333. The report observes setup through flag update only, not the printed disassembly, final return, or fallback cases that follow.
- Later top-level dispatchers `dis_ESC_0F38`, `dis_ESC_0F3A`, and VEX/AVX decoders are declared after this chunk and are not covered here, though helpers in this chunk are clearly designed for both legacy and AVX paths.
- Many referenced helper functions and math routines are defined before this range or after it; their internal semantics are inferred only from names, arguments, comments, and call sites visible here.
