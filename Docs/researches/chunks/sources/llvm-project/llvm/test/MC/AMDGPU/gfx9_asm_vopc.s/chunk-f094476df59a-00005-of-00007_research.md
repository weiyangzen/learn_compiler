## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx9_asm_vopc.s`

This chunk is part of an LLVM MC assembler test for AMDGPU GFX9 VOPC compare instructions. It is pure assembly test data with `// CHECK:` expectations, validating that mnemonics assemble to canonical disassembly forms and exact byte encodings.

Important visible instruction families include `v_cmpx_gt_*`, `v_cmpx_le_*`, `v_cmpx_lg_*`, `v_cmpx_lt_*`, and `v_cmpx_ne_*` across `f16`, `f32`, `f64`, signed integer, and unsigned integer widths. The `_e32` canonical forms are checked for normal VOPC encodings, while `_sdwa` forms validate SDWA operand selection and modifiers.

The main configuration surface is encoded in operands rather than directives: scalar/vector sources such as `s1`, `s101`, `s[2:3]`, `v1`, `v255`, `v[254:255]`, `vcc`, `exec`, `flat_scratch`, `m0`, `ttmp15`, `src_execz`, `src_scc`, `src_vccz`, and `src_lds_direct`; destination masks such as `vcc`, `s[6:7]`, `s[8:9]`, `s[100:101]`, `flat_scratch`, and `ttmp[14:15]`; literals and inline constants such as `-1`, `0`, `0.5`, `-4.0`, `0x3456`, `0xfe0b`, `0x3f717273`, and `0xaf123456`; and SDWA selectors `BYTE_0..BYTE_3`, `WORD_0`, `WORD_1`, and `DWORD`.

The test depends on LLVM’s MC test harness and FileCheck convention, though the run lines are outside this chunk. Each instruction is immediately paired with a `CHECK` line asserting both normalized assembly text and `encoding: [...]` bytes, so this file integrates as a regression test for AMDGPU assembler parsing, operand lowering, disassembly spelling, and binary encoding stability.

Notable coverage includes high register numbers (`v255`, `v[254:255]`), special register aliases (`vcc_lo`, `vcc_hi`, `exec_lo`, `exec_hi`, `flat_scratch_lo/hi`), 64-bit register-pair operands, SDWA sign extension via `sext(...)`, floating modifiers such as `-vN` and `|vN|`, defaulting behavior when only one selector is written, and alternative destinations for compare-with-exec-update instructions.

Risks are mostly maintenance risks: the chunk is highly repetitive, so generated or bulk-edited expectations can hide a single incorrect opcode byte, selector byte, or canonical spelling. The first visible line begins mid-check as `HECK:`, showing this is a partial chunk and the opening context is unavailable. Study-wise, compare opcode families by their recurring byte patterns: opcode bytes shift predictably across comparison predicate/type combinations, while source register, destination, literal, SDWA selector, negate, absolute, and sign-extension bits appear in the later bytes.
