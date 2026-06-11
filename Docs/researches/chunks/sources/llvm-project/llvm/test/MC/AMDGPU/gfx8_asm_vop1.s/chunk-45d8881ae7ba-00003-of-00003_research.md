## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx8_asm_vop1.s`

Partial chunk of a large LLVM MC AMDGPU `gfx8` VOP1 assembly regression test. The visible code is declarative test data: each instruction is followed by `// CHECK:` expectations for canonical printed form and exact byte encoding.

Purpose: validates assembler parsing, operand normalization, and binary encoding for many VOP1 instructions and their `e32`, `dpp`, and `sdwa` variants. Covered mnemonics include `v_log_f16/f32`, `v_log_legacy_f32`, `v_mov_b32`, `v_movreld_b32`, `v_movrels_b32`, `v_movrelsd_b32`, `v_nop`, `v_not_b32`, `v_rcp_*`, `v_rcp_iflag_f32`, `v_readfirstlane_b32`, `v_rndne_*`, `v_rsq_*`, `v_sin_*`, `v_sqrt_*`, and `v_trunc_*`.

Important symbols/configuration:
- `// CHECK:` lines encode FileCheck expectations; the source likely depends on a lit/FileCheck invocation outside this chunk.
- `_dpp` tests cover `quad_perm`, `row_mask`, `bank_mask`, `bound_ctrl`, row broadcast/mirror/shift/rotate, and wave shift/rotate controls.
- `_sdwa` tests cover `dst_sel`, `dst_unused`, `src0_sel`, `clamp`, source negation/absolute modifiers, and `sext(v1)` for integer-style moves/not.
- Register coverage includes VGPRs (`v1`, `v255`, pairs like `v[254:255]`), SGPRs (`s1`, `s101`, `s[100:101]`), special registers (`exec`, `vcc`, `m0`, `flat_scratch`, `tba`, `tma`, `ttmp`), and pseudo sources (`src_execz`, `src_vccz`, `src_scc`, `src_lds_direct`).
- Literal coverage includes inline constants (`-1`, `0`, `0.5`, `-4.0`) and literal immediates (`0x3f717273`, `0xaf123456`, `0x3456`, `0xfe0b`).

Dependencies: this file is tied to LLVM’s AMDGPU MC layer: assembler parser, operand matcher, instruction printer, and encoder. It also depends on FileCheck-style output matching and AMD GFX8 VOP1/DPP/SDWA encoding definitions.

Integration role: acts as a golden encoding suite. Changes to AMDGPU instruction definitions, operand aliases, default operand handling, or byte encoding should update or preserve these expectations. The test catches both semantic encoding regressions and printer canonicalization changes.

Risks:
- Highly repetitive generated-style data makes copy/paste or generator mistakes hard to spot manually.
- Defaults are behaviorally significant: omitted `src0_sel` prints as `DWORD`; omitted `dst_unused` often prints as `UNUSED_PRESERVE` or `UNUSED_PAD` depending on form; omitted DPP masks default to `0xf` in the missing field.
- Some source text canonicalizes unexpectedly, e.g. visible `bound_ctrl:0` checks as `bound_ctrl:1`, so reviewers should verify whether this reflects intended AMDGPU syntax semantics.
- This is only the final chunk; file-level run lines, target triples, and earlier instruction coverage are not visible here.

Study notes: use this as a reference map from AMDGPU VOP1 assembly syntax to encoded bytes. The most useful patterns are the repeated comparisons across base `e32`, DPP, and SDWA forms, plus the way f64 instructions require register pairs while f16/f32 forms use single VGPR destinations.
