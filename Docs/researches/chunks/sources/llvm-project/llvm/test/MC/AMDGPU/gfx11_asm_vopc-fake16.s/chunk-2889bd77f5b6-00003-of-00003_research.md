## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vopc-fake16.s`

This chunk is an LLVM MC assembler test for AMDGPU GFX11 VOPC compare instructions, specifically validating operand legality and encodings under wave32 vs wave64 modes.

Purpose:
- Tests `v_cmp_u_f32` and `v_cmp_u_f64` assembly forms.
- Verifies that the same mnemonic accepts different destination compare registers depending on execution width:
  - `vcc` is valid in `W64` and rejected in `W32`.
  - `vcc_lo` is valid in `W32` and rejected in `W64`.
- Confirms exact emitted encodings for valid cases and exact diagnostic locations for invalid cases.

Important symbols/configuration:
- `W32`, `W64`: FileCheck prefixes representing wave32 and wave64 assembler runs.
- `W32-ERR`, `W64-ERR`: Negative-check prefixes expecting assembler diagnostics.
- `v_cmp_u_f32_e32`, `v_cmp_u_f64_e32`: Expected canonical instruction forms.
- Destination operands:
  - `vcc`
  - `vcc_lo`
- Source operand coverage includes:
  - literals: `-1`, `0.5`, `0xaf123456`
  - scalar/special registers: `exec`, `exec_lo`, `exec_hi`, `m0`, `null`, `src_scc`
  - SGPRs: `s1`, `s105`, `s[2:3]`, `s[104:105]`
  - TTMPs: `ttmp15`, `ttmp[14:15]`
  - VGPRs: `v1`, `v255`, `v[1:2]`, `v[254:255]`
  - VCC aliases: `vcc`, `vcc_lo`, `vcc_hi`

Dependencies/integration role:
- Depends on LLVM’s MC assembler, AMDGPU operand parser, AMDGPU instruction definitions, and FileCheck-style test harness behavior.
- Integrates as a regression test for AMDGPU GFX11 fake16/VOPC operand validation and encoding.
- The comments encode both positive expected binary output and negative operand-validity diagnostics.

Risks:
- Very sensitive to encoding-table changes: legitimate backend encoding changes require updating byte sequences.
- Diagnostic text is asserted exactly enough to catch changes in validation behavior; wording or location changes may break the test.
- Because this is a generated-looking exhaustive operand matrix, manual edits risk introducing inconsistent `@LINE` offsets or mismatched W32/W64 expectations.
- The chunk starts mid-file, so run lines, target triples, and broader test generation context are not visible here.

Study notes:
- The central rule visible here is destination-width legality: `vcc` maps to wave64 compare results, while `vcc_lo` maps to wave32 compare results.
- `f32` cases use single VGPR/scalar-like sources; `f64` cases use register pairs where appropriate.
- Literal `0xaf123456` produces an extended 8-byte encoding, unlike inline literals/register operands that remain 4 bytes.
- The test verifies both aliases and boundary registers, such as high-numbered VGPRs/SGPRs and special registers, making it useful for studying AMDGPU source operand encoding classes.
