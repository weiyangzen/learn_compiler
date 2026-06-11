## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx9_asm_vopc.s`

This chunk is part of an LLVM MC assembler/disassembler regression test for AMDGPU GFX9 VOPC compare instructions. It consists of assembly inputs paired with `// CHECK:` expectations that verify canonical instruction spelling and exact machine-code encodings.

Important instruction families visible here include `v_cmp_gt_*`, `v_cmp_le_*`, `v_cmp_lg_*`, `v_cmp_lt_*`, `v_cmp_ne_*`, and the start of `v_cmp_neq_f16_sdwa`. Covered data types include `f16/f32/f64`, signed `i16/i32/i64`, and unsigned `u16/u32/u64`. The test checks both normal `_e32` VOPC encodings and `_sdwa` forms.

Key operands and encoding cases tested:

- Predicate destination registers: mostly `vcc`, plus SDWA destinations such as `s[6:7]`, `s[8:9]`, `s[100:101]`, `flat_scratch`, `ttmp[14:15]`.
- Scalar sources: `s1`, `s101`, `m0`, `exec_lo`, `exec_hi`, `flat_scratch_lo`, `flat_scratch_hi`, `vcc_lo`, `vcc_hi`, `ttmp15`.
- 64-bit source pairs: `exec`, `flat_scratch`, `s[2:3]`, `s[4:5]`, `s[100:101]`, `ttmp[14:15]`, `v[1:2]`, `v[254:255]`.
- Special source operands: `src_execz`, `src_vccz`, `src_scc`, `src_lds_direct`.
- Literal and inline constants: `-1`, `0`, `0.5`, `-4.0`, `0x3456`, `0xfe0b`, `0x3f717273`, `0xaf123456`.
- SDWA selectors: `src0_sel` and `src1_sel` values `BYTE_0` through `BYTE_3`, `WORD_0`, `WORD_1`, and `DWORD`.
- SDWA modifiers: `sext(vN)` for integer comparisons and `-vN` / `|vN|` for floating comparisons.

The file depends on LLVM’s lit/FileCheck-style test flow and the AMDGPU MC layer. The comments encode the expected output after assembly/disassembly, so this is not executable program logic but an ABI/binary-tooling regression surface for instruction parsing, canonical printing, and byte emission.

Integration-wise, this chunk protects the GFX9 AMDGPU assembler from regressions in VOPC opcode selection, source operand encoding, SDWA extension encoding, inline literal handling, and register class acceptance. The repeated matrix-like structure suggests generated or table-driven coverage over compare opcodes, operand classes, and SDWA variants.

Risks and maintenance notes:

- The test is highly repetitive; accidental copy/paste errors in opcode bytes or mnemonic suffixes are plausible.
- Encodings are exact byte-level contracts, so any legitimate backend encoding change requires synchronized updates.
- Some operands are architecture-specific special registers; changes in register numbering or alias handling could break many cases at once.
- This is a partial chunk, so file-level run lines, target triples, and complete coverage boundaries are not visible here.

Study notes: read each block as “assembly input followed by expected canonical output and encoding.” For VOPC `_e32`, the first bytes vary by opcode/type and source register/literal. For SDWA, the leading `0xf9` marker appears consistently, with later bytes carrying destination, source selection, sign/abs/neg modifiers, and register selection details.
