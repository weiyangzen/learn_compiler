## `sources/llvm-project/llvm/test/MC/X86/avx10.2minmax-64-att.s`
Purpose: assembler/encoding regression test for AVX10.2 `vminmax*` forms in 64-bit AT&T syntax, checked via `llvm-mc -triple x86_64 --show-encoding | FileCheck`.

Important symbols/configuration:
- Exercises `vminmaxbf16`, `vminmaxpd`, `vminmaxph`, `vminmaxps`, and scalar `vminmaxsd/sh/ss`.
- Uses immediate control byte `$123` on every form, so the test covers the trailing imm8 emission as well as mnemonic parsing.
- Covers `xmm`/`ymm`/`zmm`, `{%k7}`, `{z}`, memory operands, broadcast forms like `{1to8}`/`{1to16}`/`{1to32}`, and `{sae}` where the ISA allows it.
- Distinguishes packed opcode `0x52` from scalar opcode `0x53` in the expected encodings.

Dependencies/integration:
- Depends on LLVM X86 MC parser, EVEX encoder, AT&T pretty-printer, and FileCheck byte matching.
- Serves as backend coverage for AVX10.2 instruction definition changes, especially EVEX bits for vector length, masking, zeroing, SAE, and broadcast.

Risks:
- Pure positive coverage: no invalid-syntax or invalid-combination cases.
- Large duplicated matrix makes drift easy if one syntax/width variant is updated without the others.
- Tests encoding bytes and printed asm, but not semantic execution.

Study notes:
- The memory cases are chosen around EVEX compressed-disp boundaries (`2032/4064/8128`, `-256/-512/-1024/-2048`) to validate scale-sensitive displacement encoding.
- Broadcast lane counts track element width: BF16/PH use 16-bit element broadcasts, PS uses 32-bit, PD uses 64-bit.
- Scalar forms keep the same immediate model but narrow addressing/broadcast behavior accordingly.

## `sources/llvm-project/llvm/test/MC/X86/avx10.2minmax-64-intel.s`
Purpose: Intel-syntax companion to the previous file, verifying the same AVX10.2 `vminmax*` instruction family under `-x86-asm-syntax=intel -output-asm-variant=1`.

Important symbols/configuration:
- Same mnemonic set and width coverage as the AT&T file, including `bf16/pd/ph/ps/sd/sh/ss`.
- Confirms Intel operand ordering, memory spelling (`xmmword ptr`, `ymmword ptr`, `zmmword ptr`, element-size `word/dword/qword ptr` for broadcasts), and `{sae}` placement.
- Uses identical expected byte sequences to prove syntax-front-end differences do not alter encoding.

Dependencies/integration:
- Depends on the Intel syntax parser/printer path in LLVM MC in addition to the shared X86 encoder.
- Acts as cross-syntax parity coverage for the same AVX10.2 TableGen/MC definitions.

Risks:
- Same duplication burden as the AT&T file; maintenance errors can leave one syntax behind.
- No explicit disassembler-only coverage; this is assembler output checked against pretty-printed asm.
- Broadcast and SAE placement are easy syntax-sensitive areas; the file only checks valid placements.

Study notes:
- Good reference for LLVM’s Intel spelling of AVX10.2 controls: destination mask comes immediately after the dest reg, while `{sae}` appears as a later pseudo-operand.
- The broadcast element size in Intel syntax makes the underlying data width explicit, which helps decode why identical EVEX structures differ across `bf16/ph/ps/pd`.

## `sources/llvm-project/llvm/test/MC/X86/avx10.2satcvt-32-att.s`
Purpose: 32-bit AT&T syntax encoding test for AVX10.2 saturating conversion instructions targeting integer byte results.

Important symbols/configuration:
- Covers four conversion families and their truncating variants: `vcvt*2ibs/iubs` and `vcvtt*2ibs/iubs` for `bf16`, `ph`, and `ps`.
- Tests `xmm`/`ymm`/`zmm`, `{%k7}`, `{z}`, memory operands, broadcasts, and rounding controls visible on non-truncating `ph/ps` zmm forms (`{rn-sae}`, `{rz-sae}`) and truncating `{sae}` forms.
- Uses opcodes `0x69/0x6b` for non-truncating signed/unsigned-saturating forms and `0x68/0x6a` for truncating forms.

Dependencies/integration:
- Depends on i386 addressing support in LLVM MC plus EVEX encoding for masking, zeroing, broadcasts, and SAE/rounding bits.
- Verifies that AVX10.2 instruction definitions work correctly without 64-bit-only registers or addressing features.

Risks:
- No negative checks for forbidden rounding on widths other than the tested zmm cases.
- Coverage is broad but repetitive; omissions are hard to spot in review.
- Only byte-encoding behavior is checked, not the saturation semantics implied by the mnemonics.

Study notes:
- Broadcast factors again reveal source element width: BF16/PH use `{1to8,16,32}` while PS uses `{1to4,8,16}`.
- The 32-bit address forms intentionally stress SIB encoding with `(%esp,%esi,8)`, indexed displacements, and compressed-disp limits.
- The `ibs` vs `iubs` split is the visible signed/unsigned destination-byte distinction in mnemonic form.

## `sources/llvm-project/llvm/test/MC/X86/avx10.2satcvt-32-intel.s`
Purpose: Intel-syntax counterpart for the 32-bit AVX10.2 saturating-conversion matrix.

Important symbols/configuration:
- Mirrors the AT&T file’s instruction families, widths, masks, zeroing, broadcasts, and rounding/SAE controls.
- Validates Intel memory spelling for lane-sized operands (`xmmword/ymmword/zmmword ptr`) and scalar broadcast element sizes (`word ptr`, `dword ptr`).
- Confirms Intel syntax placement of rounding controls, e.g. `zmm2, zmm3, {rn-sae}` and truncating `..., {sae}`.

Dependencies/integration:
- Depends on LLVM’s Intel parser/printer for i386 plus the shared X86 EVEX encoder.
- Provides syntax-parity regression coverage so AVX10.2 satcvt support stays consistent across both assembly dialects.

Risks:
- Very high duplication with the AT&T file; edits must stay synchronized.
- Positive-only coverage means parser rejection rules are not asserted.
- Because the expected encodings are identical across dialects, review value is mostly in operand-order and spelling correctness.

Study notes:
- Useful as a mapping guide between AT&T source-first form and Intel destination-first form for these conversions.
- The explicit pointer sizes make it easy to see when a memory operand is a full vector load versus a broadcast-from-scalar source.

## `sources/llvm-project/llvm/test/MC/X86/avx10.2satcvt-64-att.s`
Purpose: 64-bit AT&T syntax encoding test for the same AVX10.2 saturating-conversion families, extended to x86_64 register/addressing forms.

Important symbols/configuration:
- Covers `vcvtbf162ibs/iubs`, `vcvtph2ibs/iubs`, `vcvtps2ibs/iubs`, and all `vcvtt*` truncating counterparts.
- Exercises high-numbered vector registers (`xmm23`..`zmm23`, dest `*22`) and 64-bit base/index registers (`%r8`, `%r14`), which specifically validates EVEX register extension bits.
- Includes `{%k7}`, `{z}`, broadcasts, and zmm rounding/SAE forms exactly where visible in the prompt.

Dependencies/integration:
- Depends on x86_64-specific MC parsing/encoding paths in addition to the shared AVX10.2 EVEX machinery.
- Acts as the 64-bit coverage complement to the 32-bit satcvt tests, ensuring the same opcodes survive different addressing and register-extension conditions.

Risks:
- Still only positive coverage; no tests for invalid high-register combinations or disallowed modifiers.
- Large matrix means a spec or encoder change could require many synchronized updates.
- The file validates emitted bytes, not execution behavior or feature gating.

Study notes:
- The shift from 32-bit to 64-bit mostly changes address/register encoding stress: RIP-relative addressing and extended GPR/vector register numbers are the notable additions.
- Compressed displacement thresholds scale with vector width exactly as in the 32-bit file, so these cases double as EVEX disp8*N regression points.
