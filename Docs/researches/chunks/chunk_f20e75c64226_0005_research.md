# Chunk Research: chunk_f20e75c64226_0005

Source: `sources/valgrind/VEX/priv/guest_amd64_toIR.c`
Line range: 29166-32703

## Scope Note

This chunk starts in the middle of `dis_ESC_0F38__VEX`, at the tail of the `VPMAXSD` 256-bit case, continues through the rest of the VEX `0F38` decoder, defines helper routines used by FMA4/XOP-style VEX decoding, implements the VEX `0F3A` decoder, and then contains the main AMD64 single-instruction dispatcher tail plus the exported `disInstr_AMD64` entry point. It ends with a commented-out alternative `gen_LZCNT` implementation.

## APIs and Entry Points

- `dis_ESC_0F38__VEX(...)` tail, visible from line 29166 through its return at line 30282:
  - Decodes VEX-encoded `0F 38` opcodes.
  - Returns advanced `delta` on success and original `deltaIN` on failure.
  - Mutates `*uses_vvvv` for instructions that consume the VEX source field.
  - Mutates `dres->hint` for verbose FMA decodes.

- `decode_vregW(Int count, Long delta, UChar modrm, Prefix pfx, const VexAbiInfo* vbi, IRTemp *v, UInt *dst, Int swap)` at lines 30288-30333:
  - Helper for FMA4-style operand decoding.
  - Populates up to four `V128` temps in destination/source order.
  - Resolves ModRM register or memory source, VEX `vvvv`, and an extra encoded source nibble for four-operand forms.
  - Returns the updated byte offset after consuming ModRM and, indirectly, immediate-like source encoding.

- `dis_FMA4(Prefix pfx, Long delta, UChar opc, Bool* uses_vvvv, const VexAbiInfo* vbi)` at lines 30335-30413:
  - Decodes a subset of AMD FMA4 opcodes from the `0F3A` map ranges handled later by `dis_ESC_0F3A__VEX`.
  - Uses `decode_vregW` for four-operand XMM-only forms.
  - Emits scalar or packed multiply-add IR through `Iop_MAddF32`/`Iop_MAddF64`.
  - Always marks `*uses_vvvv = True`.

- `math_VPERMILPS_128(IRTemp sV, UInt imm8)` at lines 30421-30436:
  - Local vector permutation helper for immediate-controlled 128-bit `VPERMILPS`.
  - Splits one `V128` into four 32-bit lanes and reconstructs a permuted `V128`.

- `dis_VCVTPS2PH(const VexAbiInfo* vbi, Prefix pfx, Long delta, Bool is256bit)` at lines 30439-30480:
  - Handles F16C `VCVTPS2PH` for 128-bit and 256-bit sources.
  - Converts packed FP32 to packed FP16 using `Iop_F32toF16x4` or `Iop_F32toF16x8`.
  - Writes either an XMM register destination or memory destination.

- `dis_ESC_0F3A__VEX(...)` at lines 30484-32090:
  - Decodes VEX-encoded `0F 3A` immediate opcodes.
  - Returns advanced `delta` on success and original `deltaIN` on failure.
  - Mutates `*uses_vvvv` for NDS/NDD instructions that consume VEX `vvvv`.
  - Uses `archinfo` for F16C feature gating.

- `disInstr_AMD64_WRK(...)` at lines 32103-32524:
  - Main worker for decoding one AMD64 instruction into IR.
  - Handles special Valgrind pseudo-instruction sequences before normal prefix/opcode decoding.
  - Parses legacy, REX, and VEX prefixes, validates illegal combinations, routes to the relevant escape decoder, and finalizes decode success or failure.

- `disInstr_AMD64(...)` at lines 32537-32631:
  - Exported top-level AMD64 instruction decoder.
  - Sets file-scope globals for the current IRSB/code/IP/endness.
  - Calls `disInstr_AMD64_WRK`.
  - Performs post-decode consistency checks for next-RIP assumptions and LOCK/CAS handling.

- Commented-out `gen_LZCNT` alternative at lines 32638-32698:
  - Not compiled. Documents a possible Memcheck-friendlier leading-zero-count implementation using bit propagation and population count.

## VEX `0F38` Decoder Tail

The visible `0F38` tail is a large opcode switch where each successful case emits IR and jumps to the local `decode_success` label, while misses fall through to return `deltaIN`.

- Arithmetic/vector min-max and multiply:
  - `VPMAXUW`, `VPMAXUD`, and `VPMULLD` are decoded for 128-bit and 256-bit AVX forms using generic `dis_VEX_NDS_*_simple` helpers and the relevant vector IROps (`Iop_Max16Ux8`, `Iop_Max16Ux16`, `Iop_Max32Ux4`, `Iop_Max32Ux8`, `Iop_Mul32x4`, `Iop_Mul32x8`).
  - The chunk begins at the `VPMAXSD` success path from the preceding case; the full case body is mostly outside the range.

- Specialized AVX/SSE integer helpers:
  - `VPHMINPOSUW` delegates to `dis_PHMINPOSUW_128(..., True/*isAvx*/)` for only the 128-bit 66-prefixed form.
  - Variable shifts `VPSRLVD/VPSRLVQ`, `VPSRAVD`, and `VPSLLVD/VPSLLVQ` delegate to `dis_AVX_var_shiftV_byE`, keyed by W bit and vector length. These explicitly set `*uses_vvvv = True`.

- Broadcast instructions:
  - `VPBROADCASTD/Q/B/W` are implemented inline for 128-bit and 256-bit outputs.
  - Register sources read only the low XMM lane (`getXMMRegLane32`, `getXMMRegLane64`, or low byte/word of lane 0); memory sources use `disAMode` then `loadLE`.
  - 128-bit forms write through `putYMMRegLoAndZU`, while 256-bit forms write through `putYMMReg`.
  - `VBROADCASTI128` supports only the 256-bit memory form and rejects register ModRM sources.

- Masked moves and gathers:
  - `VPMASKMOVD/Q` load and store forms delegate to `dis_VMASKMOV`, with element width selected by W bit and output width selected by VEX.L.
  - `VPGATHERDD/DQ/QD/QQ` and floating gathers `VGATHERDPS/DPD/QPS/QPD` delegate to `dis_VGATHER`.
  - Gather callers preserve `delta0` and only accept success if `dis_VGATHER` advances `delta`; this lets the helper reject illegal addressing/mask combinations without making the whole switch falsely succeed.
  - Gather forms require memory addressing (`!epartIsReg(getUChar(delta))`) and mark VEX source usage through the helper.

- FMA3:
  - Opcode ranges `0x96..0x9F`, `0xA6..0xAF`, and `0xB6..0xBF` are dispatched to `dis_FMA`.
  - Prefix requirement is 66-only, with opcode bits selecting 132/213/231 order, add/sub/negative variants, scalar/packed, and float/double.
  - Success sets `*uses_vvvv = True` and `dres->hint = Dis_HintVerbose`.

- AES:
  - `VAESIMC`, `VAESENC`, `VAESENCLAST`, `VAESDEC`, and `VAESDECLAST` decode only 128-bit 66-prefixed forms via `dis_AESx`.
  - `VAESIMC` does not consume VEX `vvvv`; the other AES rounds set `*uses_vvvv = True`.

- BMI/BMI2 integer instructions in VEX encoding:
  - `ANDN`, `BLSI`, `BLSMSK`, `BLSR`, `BZHI`, `PDEP`, `PEXT`, `MULX`, `SARX`, `SHLX`, `SHRX`, `BEXTR`, and `RORX`-adjacent dependencies are represented in this area.
  - These use GPR register helpers (`getIRegE/G/V`, `putIRegG/V`, `getIRegRDX`) and `szToITy`, `mkSizedOp`, `widenUto64`, `narrowTo`.
  - `PDEP` and `PEXT` call helper C functions `amd64g_calculate_pdep` and `amd64g_calculate_pext`.
  - Most BMI/BMI2 cases require no legacy mandatory prefix unless specified, VEX.L zero, and no legacy REX prefix. The W bit chooses 32-bit versus 64-bit operand size.
  - Flag behavior differs by instruction: `ANDN`, `BLS*`, `BZHI`, and `BEXTR` explicitly write condition-code dependency fields; `PDEP`, `PEXT`, `MULX`, and `RORX` preserve flags.

## FMA4/XOP Helper Flow

`decode_vregW` is tightly coupled to the VEX byte layout. It uses the current `delta`, the already-read `modrm`, and `getUChar(delta - 3)` to infer whether memory addressing must reserve an extra byte after the address. That dependence is subtle: callers must pass `delta` at the ModRM byte position and only in the encoding contexts expected by FMA4.

`dis_FMA4` derives operation shape from the opcode:

- `is_F32` comes from low opcode bit.
- `neg`, `alt`, and `sub` are derived from high opcode bits.
- Scalar variants are detected through `zero_64F` and `zero_96F`, causing upper lanes to be zeroed after lane computation.
- It computes two double lanes or four float lanes in a loop, using fake rounding mode and `Iop_MAddF32/F64`.
- It writes lane results with `putXMMRegLane32F` or `putXMMRegLane64F`, then zeroes the upper YMM half with `putYMMRegLane128(dst, 1, mkV128(0))`.

## VEX `0F3A` Decoder

`dis_ESC_0F3A__VEX` decodes immediate-bearing vector instructions. Common flow is:

1. Read opcode at `delta`, then advance `delta`.
2. Initialize `*uses_vvvv = False`.
3. Switch on opcode.
4. Validate mandatory prefixes, VEX.L, W, and hwcaps.
5. Read ModRM, register numbers, and immediate byte.
6. Use `disAMode(..., extra_bytes=1)` for memory forms where the immediate follows the addressing bytes.
7. Emit IR with vector lane helpers, scalar helpers, or shared sub-decoders.
8. Mark `*uses_vvvv` for instructions that consume VEX `vvvv`.
9. Return advanced `delta`; otherwise return `deltaIN`.

Major decoded groups:

- Permutes:
  - `VPERMQ/VPERMPD` permute 64-bit lanes in a 256-bit source.
  - `VPERMILPS/VPERMILPD` implement immediate lane permutation for 128-bit and 256-bit forms.
  - `VPERM2F128` and `VPERM2I128` combine 128-bit lanes from two YMM sources with immediate-selected zeroing.

- Blends:
  - `VPBLENDD`, `VBLENDPS`, `VBLENDPD`, `VPBLENDW`, and variable blends `VBLENDVPS/VBLENDVPD/VPBLENDVB`.
  - Immediate blends use `math_BLEND*` or `math_PBLENDW_128`; variable blends delegate to `dis_VBLENDV_128/256`.

- Rounding:
  - `VROUNDPS`, `VROUNDPD`, `VROUNDSS`, and `VROUNDSD`.
  - Immediate values with bits outside low nibble are rejected by breaking out of the case.
  - Rounding mode comes from immediate low bits or `get_sse_roundingmode()` when bit 2 is set.
  - 128-bit packed and scalar forms zero the upper YMM half.

- Extraction/insertion:
  - `VPEXTRB/W/D/Q`, `VEXTRACTPS`, `VINSERTF128`, `VEXTRACTF128`, `VPINSRB/D/Q`, `VINSERTPS`, `VINSERTI128`, `VEXTRACTI128`.
  - Extract-to-register forms often write the low XMM portion and zero the upper YMM half.
  - Extract-to-memory forms store the selected lane through `storeLE`.
  - `VEXTRACTF128` and `VEXTRACTI128` do not consume VEX `vvvv`, so they intentionally leave `*uses_vvvv` false.

- F16C:
  - `VCVTPS2PH` is gated by `archinfo->hwcaps & VEX_HWCAPS_AMD64_F16C`.
  - The helper writes half-width results to XMM or memory and does not use VEX `vvvv`.

- Dot-product and SAD/string/AES helpers:
  - `VDPPS` and `VDPPD` use `math_DPPS_128`/`math_DPPD_128`, with 256-bit `VDPPS` computed per 128-bit lane.
  - `VMPSADBW` uses `math_MPSADBW_128`, also per 128-bit half for YMM.
  - `VPCLMULQDQ` uses `math_PCLMULQDQ`.
  - `VPCMPxSTRx` opcodes delegate to `dis_PCMPxSTRx` and accept only helper success (`delta > delta0`), explicitly documenting that only selected glibc-observed cases are implemented.
  - `VAESKEYGENASSIST` delegates to `dis_AESKEYGENASSIST`.

- FMA4 and BMI:
  - `0x5C..0x5F`, `0x68..0x6F`, and `0x78..0x7F` are routed to `dis_FMA4` for 128-bit 66-prefixed forms only, with a FIXME noting the decoded instruction list is not enumerated.
  - `RORX` is implemented for F2-prefixed, VEX.L=0, no-legacy-REX forms, with W selecting 32/64-bit GPR size and flags preserved.

## Main Decode Worker Control Flow

`disInstr_AMD64_WRK` initializes local decode state (`delta`, `delta_start`, `sz`, `pfx`, `esc`, `dres`, `expect_CAS`) and then follows these phases:

- Special pseudo-instructions:
  - Detects a 16-byte rotate preamble followed by a sentinel `xchgq`.
  - `xchgq %rbx,%rbx`: emits an `Ijk_ClientReq` jump to model a client request.
  - `xchgq %rcx,%rcx`: moves `guest_NRADDR` into `%rax`.
  - `xchgq %rdx,%rdx`: emits a no-redirection call through `%rax`, manually pushes return address, and jumps with `Ijk_NoRedir`.
  - `xchgq %rdi,%rdi`: injects IR through `vex_inject_ir`, records current-message start/length, advances RIP, and stops with `Ijk_InvalICache`.
  - Unknown sentinel after the preamble is a decode failure.

- Prefix parsing:
  - Accepts up to seven legacy prefixes.
  - Summarizes 66, ASO, F2, F3, LOCK, segment overrides, and REX bits into `pfx`.
  - LOCK immediately sets `*expect_CAS = True`; later rejection clears it.

- VEX parsing:
  - Only active when `archinfo->hwcaps & VEX_HWCAPS_AMD64_AVX`.
  - Parses 3-byte VEX `C4` and 2-byte VEX `C5`.
  - Converts inverted VEX R/X/B and vvvv bits into `pfx` fields.
  - Maps VEX `m-mmmm` to `ESC_0F`, `ESC_0F38`, or `ESC_0F3A`; invalid maps fail.
  - Maps VEX `pp` to existing prefix bits.
  - Rejects simultaneous VEX and legacy REX prefix.

- Validation:
  - Rejects both F2 and F3 at once.
  - Rejects multiple segment overrides.
  - Rejects FS/GS overrides unless `vbi` says those segment bases are assumed constant.
  - Computes nominal operand size as 4, overridden to 2 by 66 and to 8 by REX.W.
  - Validates LOCK prefixes through `can_be_used_with_LOCK_prefix(&guest_code[delta])`.

- Escape dispatch:
  - Non-VEX instruction streams consume legacy opcode escapes `0F`, `0F 38`, or `0F 3A`, then dispatch to `dis_ESC_NONE`, `dis_ESC_0F`, `dis_ESC_0F38`, or `dis_ESC_0F3A`.
  - VEX streams dispatch by the already parsed escape to `dis_ESC_0F__VEX`, `dis_ESC_0F38__VEX`, or `dis_ESC_0F3A__VEX`.
  - If a VEX instruction handler does not mark `uses_vvvv`, the worker requires `getVexNvvvv(pfx) == 0`; otherwise the instruction is rejected as invalid encoding.
  - Decode success requires the selected handler to advance beyond `delta_at_primary_opcode`.

- Failure and success labels:
  - Failure optionally prints diagnostic bytes and prefix state, restores guest RIP to the current instruction, emits an `Ijk_NoDecode` jump, sets `dres.len = 0`, clears `*expect_CAS`, and returns.
  - Success writes next RIP when `dres.whatNext == Dis_Continue`; stop-here decodes are assumed to have already emitted their control transfer state.
  - Success sets `dres.len = delta - delta_start` and returns.

## Top-Level `disInstr_AMD64` State and Checks

`disInstr_AMD64` is the externally visible adapter from VEX to this file's global-state-heavy decoder. It sets:

- `guest_code`
- `irsb`
- `host_endness`
- `guest_RIP_curr_instr`
- `guest_RIP_bbstart`
- `guest_RIP_next_assumed`
- `guest_RIP_next_mustcheck`

It records the starting and ending IR statement indices around `disInstr_AMD64_WRK`. Two important consistency checks follow:

- If a helper predicted next RIP (`guest_RIP_next_mustcheck`) and the computed `guest_RIP_curr_instr + dres.len` differs, it prints diagnostics, re-disassembles with frontend tracing enabled, and panics.
- If LOCK prefix handling predicted a CAS (`expect_CAS`) but the emitted statement range does not contain an `Ist_CAS`, or vice versa, it re-disassembles with tracing, prints emitted statements, and panics.

## State Mutations

- Vector register state:
  - XMM/YMM writes use `putYMMReg`, `putYMMRegLoAndZU`, `putYMMRegLane*`, `putXMMRegLane*`.
  - 128-bit VEX forms usually zero the upper YMM half.

- Integer register state:
  - BMI/BMI2 and special pseudo-instructions use `putIReg*` helpers.
  - `call-noredir` explicitly decrements `%rsp` and stores the synthetic return address.

- Memory state:
  - Memory operands are loaded through `loadLE`.
  - Extract, convert-to-half, call stack, and masked move paths write through `storeLE` or helper routines.

- Flags:
  - BMI/BMI1-style instructions that define flags write `OFFB_CC_OP`, `OFFB_CC_DEP1`, `OFFB_CC_DEP2`, and `OFFB_CC_NDEP`.
  - Several BMI2 instructions explicitly preserve flags by not writing condition-code state.

- Decode metadata:
  - `delta` is the byte cursor and primary success signal.
  - `uses_vvvv` controls final VEX encoding validation.
  - `expect_CAS` links LOCK parsing to post-decode IR validation.
  - `dres.whatNext`, `dres.jk_StopHere`, `dres.hint`, and `dres.len` describe dispatcher control flow.

## Dependencies

- Prefix and operand helpers from earlier chunks:
  - `have66noF2noF3`, `haveF2no66noF3`, `haveF3no66noF2`, `haveNo66noF2noF3`, `haveREX`, `haveLOCK`, `getRexW`, `getRexR`, `getRexX`, `getRexB`, `getVexL`, `getVexNvvvv`.
  - `gregOfRexRM`, `eregOfRexRM`, `gregLO3ofRM`, `epartIsReg`, `disAMode`, `getUChar`.

- IR construction helpers:
  - `newTemp`, `assign`, `stmt`, `mkexpr`, `mkU8`, `mkU32`, `mkU64`, `mkU`, `mkV128`, `loadLE`, `storeLE`, `binop`, `unop`, `triop`, `IRExpr_Qop`, `IRExpr_ITE`, `mkIRExprCCall`.

- Register helpers:
  - GPR helpers such as `getIRegE`, `getIRegG`, `getIRegV`, `getIRegRDX`, `putIRegG`, `putIRegV`, `putIRegRAX`, `putIReg64`.
  - XMM/YMM helpers such as `getXMMReg`, `getYMMReg`, lane extractors, and lane writers.

- Vector math helpers defined outside this chunk:
  - `breakupV128to32s`, `breakupV128to64s`, `breakupV256to32s`, `breakupV256to64s`, `breakupV256toV128s`, `mkV128from32s`, `math_BLEND*`, `math_PBLENDW_128`, `math_PALIGNR_XMM`, `math_DPPS_128`, `math_DPPD_128`, `math_MPSADBW_128`, `math_PCLMULQDQ`, `math_INSERTPS`, `math_PINSR*`, and many `dis_*` sub-decoders.

- Helper C calls:
  - `amd64g_calculate_pdep`
  - `amd64g_calculate_pext`
  - Other dirty helpers and IR injection hooks are referenced indirectly or directly through `vex_inject_ir`.

- Architecture metadata:
  - `archinfo->hwcaps` gates AVX VEX parsing and F16C instruction availability.
  - `vbi->guest_amd64_assume_fs_is_const` and `vbi->guest_amd64_assume_gs_is_const` gate segment override acceptance.

## Risks and Edge Cases

- The chunk starts mid-case, so the full `VPMAXSD` context depends on the previous chunk.
- `delta` advancement is the central correctness signal. Any helper that advances incorrectly can cause either false decode success, wrong instruction length, or incorrect RIP update.
- Many immediate-bearing memory forms rely on `disAMode(..., extra_bytes=1)` so address decoding does not consume the following immediate. This is easy to break when adding new cases.
- `uses_vvvv` must be correct. If an instruction consumes VEX `vvvv` but fails to set it, valid encodings can be rejected. If it is set for an instruction that does not use `vvvv`, invalid encodings can be accepted.
- 128-bit VEX forms must generally zero upper YMM bits. Some cases do this manually with lane writes, and omissions could preserve stale upper state.
- Gather decoding is intentionally conservative: helper non-advance means failure. Future edits must preserve the `delta0` check to avoid accepting helper-rejected gathers.
- `decode_vregW` depends on `getUChar(delta - 3)` and on caller byte-position conventions. This is fragile and should be treated as tightly bound to the FMA4 call path.
- `dis_FMA4` has a FIXME in the parent decoder that the instruction list is not enumerated. The opcode ranges are broad, so support boundaries are not obvious from local comments.
- `VCVTPS2PH` register destinations always write through `putYMMRegLoAndZU` even for half-width results; correctness depends on the helper's packing and zero-extension assumptions.
- LOCK handling spans prefix parsing, opcode validation, individual instruction lowering, and top-level CAS verification. A new locked instruction implementation must update both decode allowance and emitted `Ist_CAS` behavior consistently.
- Segment overrides are rejected unless the ABI info says FS/GS bases are constant. This means instruction support is context-sensitive and can fail for otherwise valid machine code.
- Special pseudo-instruction detection reads 19 bytes from `guest_code + delta` without local bounds checks; the surrounding VEX translation infrastructure must guarantee enough accessible bytes.

## Unresolved Cross-Chunk References

- Earlier definitions of prefix flags, VEX bit interpretation, register naming, and register read/write helpers are required to fully verify operand selection.
- Most shared SIMD math helpers and sub-decoders (`dis_VGATHER`, `dis_VMASKMOV`, `dis_FMA`, `dis_AESx`, `dis_PCMPxSTRx`, extraction/insertion helpers, blend helpers) are outside this line range.
- The full `dis_ESC_0F38__VEX` function prologue and earlier cases are outside this chunk, including local variable initialization and earlier opcode handling.
- The non-VEX decoders (`dis_ESC_NONE`, `dis_ESC_0F`, `dis_ESC_0F38`, `dis_ESC_0F3A`) and VEX `0F` decoder are only called here, not defined here.
- The top-of-file description of special pseudo-instruction sequences is referenced but not in this chunk.
- `can_be_used_with_LOCK_prefix` is called here but implemented earlier.
- The semantics of `guest_RIP_next_assumed` and where helpers set it are only validated here; producers are elsewhere.
- Dirty/helper functions such as `amd64g_calculate_pdep`, `amd64g_calculate_pext`, and `vex_inject_ir` are external to this chunk.
