# Chunk Research: chunk_1bc63185d65f_0004

Source: `sources/valgrind/VEX/priv/guest_amd64_toIR.c`, lines 22334-29165.

## Scope

This chunk covers the end of the legacy `0F` escape decoder, complete top-level decoders for `0F 38` and `0F 3A`, most of the VEX `0F` decoder, and the beginning of the VEX `0F 38` decoder. The requested range begins inside an existing `0F C7` case and ends inside `dis_ESC_0F38__VEX` while decoding opcode `0x3D`.

## APIs and Entry Points

- Tail of the enclosing legacy `0F` decoder: handles `RDRAND`/`RDSEED`, `BSWAP`, MMX dispatch, `{F}EMMS`, and fallback calls to SSE2/SSE3/SSE4 decoders before returning `deltaIN` on failure.
- `dis_ESC_0F38(dres, archinfo, vbi, pfx, sz, deltaIN)`: decodes non-VEX `0F 38` instructions directly for `MOVBE`, delegates SSSE3/SSE4, then restarts and handles `ADCX`/`ADOX`.
- `dis_ESC_0F3A(dres, archinfo, vbi, pfx, sz, deltaIN)`: delegates non-VEX `0F 3A` SSSE3 and SSE4 immediate-form decoding.
- VEX helper APIs for 128-bit and 256-bit operations:
  - `dis_VEX_NDS_128_AnySimdPfx_0F_WIG`, `_simple`, `_complex`.
  - `dis_VEX_NDS_256_AnySimdPfx_0F_WIG`, `_simple`, `_complex`.
  - `dis_AVX128_E_V_to_G`, `dis_AVX256_E_V_to_G`, plus scalar lane variants for low 32-bit and low 64-bit operations.
  - Shift helpers for scalar shift counts, vector shift counts, and immediate shifts: `dis_AVX128_shiftV_byE`, `dis_AVX256_shiftV_byE`, `dis_AVX_var_shiftV_byE`, `dis_AVX128_shiftE_to_V_imm`, `dis_AVX256_shiftE_to_V_imm`.
  - Comparison helpers `dis_AVX128_cmp_V_E_to_G` and `dis_AVX256_cmp_V_E_to_G`.
  - Unary helpers for AVX128/AVX256 all-lane operations.
- Conversion and vector math helpers: `dis_CVTDQ2PD_256`, `dis_CVTPD2PS_256`, `math_VPUNPCK_*_YMM`, `math_VPACK*_*_YMM`, `math_PERMIL*`, and `math_VPERMD`.
- `dis_ESC_0F__VEX(dres, uses_vvvv, archinfo, vbi, pfx, sz, deltaIN)`: large VEX `0F` opcode switch.
- `dis_SHIFTX`, `dis_FMA`, `dis_VMASKMOV`, and `dis_VGATHER`: helper decoders used by VEX `0F 38` logic.
- `dis_ESC_0F38__VEX(dres, uses_vvvv, archinfo, vbi, pfx, sz, deltaIN)`: begins VEX `0F 38` switch and is only partially contained in this chunk.

## Control Flow

- Legacy tail:
  - `RDRAND`/`RDSEED` require `0F C7 /6` or `/7`, register E operand, no `F2/F3`, valid operand size, and relevant `archinfo->hwcaps`. Success emits dirty helper calls and returns updated `delta`; otherwise falls through to failure.
  - `BSWAP` accepts opcodes `0xC8` through `0xCF` with no `F2/F3`, only size 4 or 8, and writes back to the REX.B-selected integer register.
  - MMX opcodes are attempted only when no SIMD prefix is present. The detailed implementation is delegated to `dis_MMX`.
  - `{F}EMMS` are handled as corner cases, then the decoder tries SSE2, SSE3, and SSE4 helper decoders in order. If none accepts, it returns `deltaIN`.
- `dis_ESC_0F38`:
  - Direct switch first handles `MOVBE` load/store opcodes `0xF0` and `0xF1` for memory-only E operands.
  - It then tries SSSE3 and SSE4 helper decoders.
  - It deliberately resets `delta` to `deltaIN` before trying later direct cases, so earlier failed delegate attempts do not leak partial byte consumption.
  - `ADCX` and `ADOX` share opcode `0xF6`, are gated on prefix (`66` or `F3`) and AVX hwcaps, and use `dis_op2_E_G` with carry or overflow flag variants.
- `dis_ESC_0F3A`:
  - Contains no local opcode handling in this range beyond an empty switch. It only tries `dis_ESC_0F3A__SupSSE3` and `dis_ESC_0F3A__SSE4`, then fails.
- VEX helpers:
  - Most helpers read ModRM, select destination from `gregOfRexRM`, source E from register or `disAMode`, source V from `getVexNvvvv`, emit IR, set `*uses_vvvv`, and return updated `delta`.
  - Generic binary helpers choose either a direct `IROp` or a provided math callback. Ops requiring rounding mode use `get_FAKE_roundingmode`.
  - Scalar-lane AVX helpers preserve upper XMM lanes from V where x86 semantics require it, then zero the upper YMM half.
  - Comparison helpers decode an immediate predicate through `findSSECmpOp`; invalid predicates return the original `delta` to signal failure.
- `dis_ESC_0F__VEX`:
  - Initializes `*uses_vvvv = False`, switches on the VEX `0F` opcode byte, and returns `deltaIN` unless a case jumps to `decode_success`.
  - Cases are grouped by opcode with prefix and VEX.L/REX.W checks. Successful cases either inline IR emission or delegate to the helpers above and then jump to `decode_success`.
  - Opcode coverage in this chunk includes VEX moves (`VMOVSD/SS`, `VMOVUPS/UPD`, `VMOVAPS/APD`, `VMOVDQA/DQU`, `VMOVD/Q`, `VMOVNT*`, `VLDDQU`), unpack/shuffle/insert/extract families, scalar and packed conversions, compares, arithmetic, logical ops, packed integer ops, shifts, horizontal add/sub, `VZEROUPPER`, `VZEROALL`, `VSTMXCSR`, and `VLDMXCSR`.
- `dis_ESC_0F38__VEX`:
  - Starts with SSSE3/AVX2-style vector helpers and a switch beginning at opcode `0x00`.
  - This chunk covers opcodes `0x00` through the start of `0x3D`, including shuffles, horizontal add/sub, sign/abs, permutes, tests, broadcasts, packed extend/narrow, mask moves, and min/max/compare operations.

## State and Effects

- Guest integer register state is read and written through helpers such as `getIReg*`, `putIReg*`, `getIRegE/G/V`, and `putIRegG/E`.
- XMM/YMM state is accessed through `getXMMReg`, `getYMMReg`, lane helpers, and `putYMMReg*` helpers. AVX128 instructions commonly zero the upper 128 bits via `putYMMRegLoAndZU` or `putYMMRegLane128(..., 1, mkV128(0))`.
- Memory state is read and written with little-endian `loadLE` and `storeLE`. Masked operations use guarded IR statements (`IRStmt_LoadG`, `IRStmt_StoreG`).
- Alignment-sensitive instructions call `gen_SIGNAL_if_not_16_aligned` or `gen_SIGNAL_if_not_32_aligned` before aligned loads/stores.
- `RDRAND`/`RDSEED` use `IRDirty` calls to `amd64g_dirtyhelper_RDRAND` or `amd64g_dirtyhelper_RDSEED`; they write the destination register and update the condition-code pseudo-state with `AMD64G_CC_OP_COPY`, carry as success, and other flags cleared.
- `ADCX`/`ADOX` update arithmetic state through `dis_op2_E_G` using carry or overflow flag-specific modes.
- `VSTMXCSR`/`VLDMXCSR` delegate MXCSR state handling.
- `VZEROUPPER` clears high 128-bit lanes of all 16 YMM registers. `VZEROALL` clears all visible YMM register contents.
- `dis_VGATHER` has nontrivial state updates: it updates the mask register to sign-bit masks, conditionally loads selected lanes, clears gathered mask lanes, may zero upper lanes, and avoids invalid AVSIB register combinations by failing early.

## Dependencies

- Decoder byte and prefix machinery: `getUChar`, `Prefix`, `have66noF2noF3`, `haveF2no66noF3`, `haveF3no66noF2`, `haveNo66noF2noF3`, `haveF2orF3`, `haveVEX`, `getVexL`, `getVexNvvvv`, `getRexW`, and REX-aware register selectors.
- Address decoding: `disAMode`, `disAVSIBMode`, `handleAddrOverrides`, and `VexAbiInfo`.
- Hardware capability checks: `VexArchInfo` and `VEX_HWCAPS_AMD64_RDRAND`, `VEX_HWCAPS_AMD64_RDSEED`, `VEX_HWCAPS_AMD64_AVX`.
- IR construction APIs: `newTemp`, `assign`, `stmt`, `mkexpr`, `mkU*`, `mkV128`, `unop`, `binop`, `triop`, `IRExpr_ITE`, `IRExpr_Qop`, `IRStmt_Dirty`, `IRStmt_LoadG`, `IRStmt_StoreG`, `loadLE`, `storeLE`.
- VEX IR operations: vector integer, vector floating, conversion, compare, pack, unpack, permutation, shift, min/max, average, multiply-add, and rounding-mode operations.
- Shared math and decoder helpers defined outside or in earlier chunks: `math_BSWAP`, `dis_MMX`, `do_EMMS_preamble`, SSE/SSSE3/SSE4 decoders, `findSSECmpOp`, `requiresRMode`, conversion helpers, shuffle helpers, horizontal arithmetic helpers, `math_PSRLDQ`, `math_PSLLDQ`, `math_PMULUDQ_*`, `math_PMADDWD_*`, `math_PSADBW_*`, `dis_STMXCSR`, `dis_LDMXCSR`, and many `dis_*` conversion/move helpers.
- Diagnostic output uses `DIP` and register/memory name helpers such as `nameXMMReg`, `nameYMMReg`, `nameIReg*`, and `dis_buf`.

## Risks and Edge Cases

- Several comments explicitly note missing or approximate feature gating: non-VEX SSSE3/SSE4 decoders are tried without consulting guest hwcaps, and `ADCX`/`ADOX` are only roughly gated on AVX.
- Rounding uses `get_FAKE_roundingmode` in generic helpers and FMA, with comments marking rounding as unresolved. Some conversion paths use `get_sse_roundingmode`.
- The chunk contains TODO/FIXME comments for alignment checks on scalar `VMOVSD/SS` memory forms and for commoning 128/256 helper implementations.
- Some instruction documentation is questioned in comments, especially `VMOVQ` forms around opcode `0x7E` and REX.W ambiguity.
- Scalar AVX instructions require careful lane preservation and upper-YMM zeroing; mistakes here would produce subtle architectural state bugs.
- `dis_AVX_var_shiftV_byE` uses per-lane decomposition and manual zero/sign-fill semantics for out-of-range shift counts; it is sensitive to size and signedness.
- Gather emulation uses conditional loads with `RSP` as a safe fallback address expression when the mask lane is false. This avoids unwanted faults but is subtle and depends on IR conditional semantics.
- `dis_FMA` builds operand order from opcode bits and then rearranges operand arrays. Incorrect order or negation handling would affect many FMA3 opcodes.
- Decode-failure convention is mixed: most large switch cases return `deltaIN` through a common failure path, while some helpers return their input `delta` on invalid subforms. Callers compare deltas to distinguish success.

## Unresolved Cross-Chunk References

- The requested range starts in the middle of a larger legacy `0F` decoder. The setup for the surrounding switch, local variables, and the earlier part of opcode `0xC7` are in a previous chunk.
- `dis_ESC_0F38__VEX` continues past line 29165. Opcode `0x3D` is incomplete in this chunk: the 256-bit `VPMAXSD` case has selected `Iop_Max32Sx8` but the success jump and following cases are in the next chunk.
- Many helpers called here are defined outside this chunk, including most SSE/SSSE3/SSE4 decoders, conversion helpers, shuffle/math helpers, MMX decoding, MXCSR helpers, and dirty helper implementations.
- The top-level dispatcher that chooses between non-VEX `0F`, `0F38`, `0F3A`, VEX `0F`, and VEX `0F38` is outside this range.
