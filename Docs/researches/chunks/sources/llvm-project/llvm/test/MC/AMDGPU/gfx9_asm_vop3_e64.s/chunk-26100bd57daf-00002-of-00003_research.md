## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx9_asm_vop3_e64.s`

This chunk is part of an LLVM MC assembler/disassembler regression test for AMDGPU `gfx9` VOP3 E64 instruction encodings. It consists of assembly inputs paired with `// CHECK:` expectations that verify printed instruction text and exact 8-byte machine encodings.

Important covered instruction families include `v_fma_*`, `v_interp_*_f16`, `v_ldexp_*`, `v_lerp_u8`, `v_lshl_add_u32`, `v_lshl_or_b32`, `v_lshlrev_b64`, `v_lshrrev_b64`, many `v_mad*` variants, and `v_max*` variants. The tests exercise operand encoding across vector registers, scalar registers, register pairs, special registers, inline constants, modifiers, and output controls.

Key syntax and encoding features under test:

- Register forms: `vN`, `v[N:M]`, `sN`, `s[N:M]`, `vcc`, `vcc_lo`, `vcc_hi`, `exec`, `exec_lo`, `exec_hi`, `flat_scratch`, `flat_scratch_lo`, `flat_scratch_hi`, `m0`, `ttmp15`, `ttmp[14:15]`.
- Literal-like inline constants: `-1`, `0`, `0.5`, `-4.0`.
- Special source operands: `src_execz`, `src_scc`, `src_vccz`, `src_lds_direct`.
- Source modifiers: negation such as `-v1`, absolute value such as `|v3|`, and combined absolute-value coverage across operands.
- VOP3 output modifiers: `clamp`, `div:2`, `mul:2`, `mul:4`.
- Half/int16 operand selection: `op_sel:[...]` and `high`.
- Attribute interpolation operands: `attr0.x` through components and boundary-like attributes such as `attr31.x` and `attr32.x`.

Dependencies are implicit LLVM test infrastructure: this file is meant to be consumed by LLVM’s MC test runner with FileCheck-style `CHECK` comments. The visible code has no functions or runtime dependencies; its integration role is as data-driven coverage for the AMDGPU assembler/disassembler encoding tables and operand parser/printer.

The main risk is brittleness: every expected byte sequence is a contract with the AMDGPU encoding definitions. A legitimate change in operand naming, alias printing, register encoding, modifier bit layout, or instruction availability can require widespread updates. The chunk also intentionally tests invalid-looking combinations for some integer operations with float inline constants like `0.5` and `-4.0`; changes to operand validation could affect these expectations.

Study notes: compare repeated patterns across instruction families to understand VOP3 E64 field layout. The first bytes vary with destination and opcode, middle bytes encode source operands, and high bits encode modifiers such as negation, absolute value, `clamp`, `op_sel`, and output scaling. The chunk is partial: it begins after an earlier instruction’s check and ends in the middle of a `v_max_f64` check, so conclusions should be limited to the visible test cases.
