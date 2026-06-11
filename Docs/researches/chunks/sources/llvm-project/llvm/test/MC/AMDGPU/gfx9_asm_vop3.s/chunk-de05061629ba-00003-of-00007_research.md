## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx9_asm_vop3.s`

This chunk is part of an LLVM MC AMDGPU assembler/disassembler encoding test for `gfx9` VOP3 E64 compare instructions. It consists of assembly instructions paired with `// CHECK:` expectations that verify exact printed assembly and emitted byte encodings.

Important visible instruction families include `v_cmp_*_e64` and `v_cmpx_*_e64` variants for floating-point, signed integer, and unsigned integer comparisons: `ngt`, `nle`, `nlg`, `nlt`, `o`, `t`, `tru`, `u`, `class`, `eq`, and `f`. Operand widths covered include `f16`, `f32`, `f64`, `i16`, `i32`, `i64`, `u16`, `u32`, and `u64`.

The test exercises many operand forms: scalar destination pairs like `s[10:11]`, `s[12:13]`, `s[100:101]`; special destinations such as `vcc`, `exec`, `flat_scratch`, and `ttmp[14:15]`; vector operands including `v1`, `v2`, `v255`, `v[1:2]`, `v[2:3]`, `v[254:255]`; scalar sources like `s1`, `s2`, `s101`, `s[4:5]`; and special sources such as `m0`, `exec`, `exec_lo`, `exec_hi`, `flat_scratch_lo`, `flat_scratch_hi`, `vcc_lo`, `vcc_hi`, `src_execz`, `src_scc`, `src_vccz`, and `src_lds_direct`. It also checks literal/immediate forms like `-1`, `0`, `0.5`, and `-4.0`.

The main integration role is ABI/binary-tooling relevant: each instruction spelling is tied to a precise 8-byte VOP3 E64 encoding. This guards LLVM’s AMDGPU MC layer against regressions in operand parsing, register encoding, modifier bits, and disassembly formatting. Visible modifiers include negation (`-v1`, `-v[1:2]`), absolute value (`|v2|`, `|v[2:3]|`), combined abs modifiers, and `clamp`; the encodings show these affecting specific high bits.

Dependencies are implicit in LLVM’s lit/FileCheck test infrastructure and the AMDGPU MC assembler/disassembler backend. The visible file content itself has no functions or includes; its “symbols” are instruction mnemonics, register names, operand modifiers, and expected byte arrays.

Risks are typical for generated or exhaustive encoding tests: the file is highly repetitive, so single-byte mistakes are easy to miss during review; visible chunk boundaries are partial, starting mid-line and ending mid-instruction, so conclusions should be limited to the shown cases. Changes to AMDGPU register aliases, VOP3 operand rules, or disassembly formatting would require coordinated updates to many `CHECK` lines.

Study notes: compare rows across widths to learn opcode byte patterns, for example `f16`, `f32`, and `f64` variants often differ in the third encoding byte. Compare source-position swaps to see how register fields move in bytes 4-6. Modifier tests are especially useful for understanding VOP3 E64 encoding bits: negating src0/src1 and applying abs/clamp changes otherwise identical byte sequences.
