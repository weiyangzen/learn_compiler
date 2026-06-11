## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx9_asm_vop3.s`

This chunk is a generated-style LLVM MC assembly test for AMDGPU GFX9 VOP3 E64 compare-with-exec-update instructions, mainly `v_cmpx_*_e64`. Each instruction is paired with a `// CHECK:` FileCheck expectation that verifies the printed instruction form and exact 8-byte machine encoding.

Important visible instruction families include comparison predicates and types: `f`, `ge`, `gt`, `le`, `lg`, and `lt` over `f16/f32/f64`, signed integer `i16/i32/i64`, and unsigned integer `u16/u32/u64`. The chunk exercises destination condition registers/masks such as `exec`, `flat_scratch`, `s[100:101]`, `s[10:11]`, `s[12:13]`, `ttmp[14:15]`, and `vcc`.

The operand coverage is broad and ABI/encoding-relevant: VGPR scalars and pairs (`v1`, `v2`, `v255`, `v[1:2]`, `v[2:3]`, `v[254:255]`), SGPRs and pairs (`s1`, `s2`, `s[2:3]`, `s[100:101]`), special registers (`exec`, `exec_lo`, `exec_hi`, `vcc`, `vcc_lo`, `vcc_hi`, `flat_scratch`, `m0`, `ttmp15`), special source pseudo-registers (`src_execz`, `src_vccz`, `src_scc`, `src_lds_direct`), and inline literals/immediates (`-1`, `0`, `0.5`, `-4.0`). Floating compares also cover source modifiers: negation (`-v1`, `-v2`, `-v[1:2]`), absolute value (`|v1|`, `|v2|`, paired variants), and `clamp`.

The integration role is to lock down AMDGPU assembler encoding and disassembly/printing behavior for GFX9 VOP3 E64 compares. The `CHECK` lines make this a regression test for operand-class acceptance, register encoding numbers, modifier bits, clamp bits, and opcode selection across type/predicate variants.

Key risks are mostly maintenance risks: the file is highly repetitive, so a single systematic generator or TableGen encoding change can require many updates. Some encodings differ only by one byte or bit, making copy/paste mistakes hard to spot manually. The chunk is partial, so the visible evidence does not show the test’s `RUN:` lines, target triple, or complete instruction coverage.

Study notes: focus on recurring encoding patterns. Destination register selection appears in the first byte (`s[10:11]` as `0x0a`, `exec` as `0x7e`, `flat_scratch` as `0x66`, `vcc` as `0x6a`, `ttmp[14:15]` as `0x7a`). Predicate/type selection is reflected in the opcode byte sequence, e.g. `v_cmpx_ge_f32_e64` uses `0x56`, `v_cmpx_gt_f32_e64` uses `0x54`, `v_cmpx_le_f32_e64` uses `0x53`, and `v_cmpx_lt_f32_e64` uses `0x51`. Modifier tests show compact bit changes: `clamp` sets `0x80` in the second byte, abs modifiers set low bits there, and negation affects the final byte.
