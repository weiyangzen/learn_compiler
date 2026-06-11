## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx10_asm_vopc.s`

Partial LLVM MC regression test for AMDGPU GFX10 VOPC compare instruction assembly. The visible chunk exercises `v_cmp_*` opcodes for `gfx1010` under both `+wavefrontsize32` and `+wavefrontsize64`, validating encodings and rejecting mode-invalid result operands.

Important configuration is in the `RUN:` lines. The test invokes `llvm-mc -triple=amdgcn -mcpu=gfx1010` with `-show-encoding`, then checks output through `FileCheck` prefixes `W32` and `W64`. Separate negative runs redirect diagnostics and use `W32-ERR`/`W64-ERR` with `--implicit-check-not=error:` to ensure only expected operand-mode errors occur. `not llvm-mc` is used because the full file intentionally includes invalid cases for each mode.

The main symbols are AMDGPU assembly mnemonics rather than program symbols. Covered instruction families include visible `v_cmp_*_f32`, `v_cmp_*_f64`, `v_cmp_*_i32`, `v_cmp_*_i16`, `v_cmp_*_i64`, `v_cmp_*_u64`, and `v_cmp_class_*`. The test systematically varies destination mask registers: `vcc` is valid in wave64 and rejected in wave32, while `vcc_lo` is valid in wave32 and rejected in wave64. Source operand coverage includes VGPRs (`v1`, `v255`, register pairs like `v[1:2]`, `v[254:255]`), SGPRs (`s1`, `s101`, `s[2:3]`, `s[100:101]`), special registers (`vcc_lo`, `vcc_hi`, `vcc`, `exec_lo`, `exec_hi`, `exec`, `m0`), inline literals (`0`, `-1`, `0.5`, `-4.0`), and literal constants requiring trailing dword encoding (`0xaf123456`, `0x3f717273`, `0xfe0b`, `0x3456`).

Dependencies are LLVM’s AMDGPU assembler/disassembler encoding tables, `llvm-mc`, and `FileCheck`. The file integrates into LLVM’s MC test suite as an ABI/binary-tooling guard: it pins exact machine-code byte sequences for GFX10 VOPC encodings and verifies operand legality changes with wavefront size.

Risks are mainly maintenance and coverage drift. The test is large and generated-looking, so updates to register numbering, operand constraints, literal encoding, or wavefront-specific VCC handling can cause broad failures. Because the chunk is partial, later sections may add more opcodes or invalid forms not visible here.

Study notes: VOPC encodings here show opcode progression in the high bytes, while source operand encodings expose AMDGPU’s register and inline-constant numbering. Pay attention to the destination convention: `vcc` vs `vcc_lo` is the central wave64/wave32 distinction being tested. Literal operands append a 32-bit little-endian immediate after the base 4-byte instruction.
