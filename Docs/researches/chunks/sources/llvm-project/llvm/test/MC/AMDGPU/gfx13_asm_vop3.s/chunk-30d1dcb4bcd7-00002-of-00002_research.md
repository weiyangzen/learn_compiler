## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx13_asm_vop3.s`

This chunk is a large AMDGPU MC assembly/disassembly regression test for GFX13 VOP3-style instructions. It enumerates valid instruction forms and expected byte encodings for many vector ALU, packed conversion, permutation, SAD/MSAD, min/max, lane, and special scalar-result vector instructions.

Important visible test symbols/configuration:
- Check prefixes include `GFX13`, `GFX13-ASM`, `GFX13-DIS`, `W32`, `W64`, `W32-ERR`, and `W64-ERR`.
- `GFX13` comments assert canonical disassembly plus exact encodings.
- `GFX13-ASM` / `GFX13-DIS` split cases where assembler syntax accepts a semantic literal like `0.5`, but disassembly prints the raw immediate form such as `0x3800`.
- `W32` and `W64-ERR` verify wave32-only instructions reject wave64 mode, especially `v_permlane_*` and packed scale conversion instructions.
- `W32-ERR` / `W64` pairs validate carry-out operand width differences for `v_sub_co_u32` and `v_subrev_co_u32`.

Instruction families covered in this chunk include:
- Integer/bit ops: `v_mul_hi_i32`, `v_mul_hi_u32`, `v_mul_lo_u16`, `v_mul_lo_u32`, `v_or3_b32`, `v_or_b16`, `v_xor3_b32`, `v_xor_b16`, `v_sub_nc_*`.
- SAD/MSAD/XAD: `v_msad_u8`, `v_qsad_pk_u16_u8`, `v_sad_*`, `v_xad_u32`.
- Permute/lane ops: `v_perm_b32`, `v_perm_pk16_*`, `v_permlane*`, `v_readlane_b32`, `v_writelane_b32`.
- Floating min/max forms: `v_minimum*`, `v_maximum*`, mixed `v_minimummaximum*`, `v_maximumminimum*`.
- Conversion/special packed ops: `v_cvt_sr_pk_f16_f32`, `v_cvt_pk_f16_f32`, `v_cvt_sr_pk_bf16_f32`, `v_cvt_scalef32_*`.
- Special scalar-result math: `v_s_exp_*`, `v_s_log_*`, `v_s_rcp_*`, `v_s_rsq_*`, `v_s_sqrt_*`.

Dependencies and integration role:
- This is test source for LLVM’s AMDGPU MC layer. The visible dependency is the MC/FileCheck-style test convention: source assembly lines are paired with expected diagnostics or encodings.
- It validates parser operand classes, modifier parsing, immediate literal encoding, disassembler printing, register encoding, wave-size feature gating, and VOP3 encoding layout for GFX13.
- The chunk is ABI/binary-tooling relevant because it locks exact emitted machine-code bytes for instructions that assemblers, disassemblers, object tools, and downstream GPU code generators depend on.

Notable operand coverage:
- Scalar registers: `s1`, `s105`, `s[12:13]`, `s[104:105]`.
- Vector registers and ranges: `v1`, `v255`, `v[1:2]`, `v[20:27]`, `v[6:37]`.
- Special registers: `vcc_lo`, `vcc_hi`, `vcc`, `exec_lo`, `exec_hi`, `exec`, `m0`, `ttmp15`, `ttmp[14:15]`, `src_scc`, `null`.
- Literals: `-1`, `0.5`, `2`, `4`, `100`, `100.0`, `0xfe0b`, `0xaf12`, `0xaf123456`, `0xaf121234`.
- Modifiers: `clamp`, `mul:2`, `mul:4`, `div:2`, `op_sel:[...]`, absolute `|x|`, negation `-x`, and combined `-|x|`.

Risks:
- The file is highly repetitive, so accidental copy/paste drift can silently test the wrong opcode, operand, or expected byte.
- Some instructions intentionally differ between assembly and disassembly spelling; collapsing `GFX13-ASM` and `GFX13-DIS` expectations could break valid behavior.
- Wave32/wave64 diagnostics are part of the contract here; changing operand classes or feature predicates may require updating both success and error checks.
- Packed/ranged register operands are sensitive to alignment and width; incorrect range handling would likely show up in these exact encodings.
- Literal handling is subtle for 16-bit forms, where `0.5` may assemble compactly but disassemble as a raw 16-bit immediate.

Study notes:
- Treat this as an encoding matrix, not hand-written examples of meaningful shader code.
- Compare similar instruction blocks by opcode byte changes while operand encodings stay stable.
- The `v_sub*_co_u32` blocks are useful for studying carry-out operand validation across wave sizes.
- The `v_cvt_scalef32_*` blocks show newer packed low-precision conversion forms and their wave32-only gating.
- The min/max sections exercise GFX13 IEEE-style `minimum`/`maximum` naming and modifiers across f16/f32/f64 and 3-input variants.
