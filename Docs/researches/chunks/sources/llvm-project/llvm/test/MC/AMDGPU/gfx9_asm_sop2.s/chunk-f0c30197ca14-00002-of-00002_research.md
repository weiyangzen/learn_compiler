## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx9_asm_sop2.s`

Partial view of an LLVM MC assembler test for AMDGPU GFX9 SOP2 scalar ALU encodings. This chunk focuses on `s_xor_b32` and `s_xor_b64` forms, verifying accepted operands and exact machine-code bytes through `// CHECK:` directives.

Important visible symbols and cases:
- `s_xor_b32` coverage includes scalar destinations and special destinations such as `ttmp15`, `vcc_hi`, and `vcc_lo`.
- `s_xor_b64` coverage includes 64-bit scalar register pairs and named 64-bit registers: `exec`, `flat_scratch`, `vcc`, `ttmp[14:15]`, and `s[100:101]`.
- Source operand coverage includes SGPR pairs, special status sources `src_execz`, `src_scc`, `src_vccz`, inline constants like `-1`, `0`, `0.5`, `-4.0`, and literal constants such as `0x3f717273` and `0xaf123456`.
- Literal operands are checked with appended 32-bit little-endian literal bytes, e.g. `0x3f717273` encodes as `0x73,0x72,0x71,0x3f`.

Dependencies and integration role:
- The file depends on LLVM’s MC test infrastructure and FileCheck-style `CHECK` comments.
- It exercises AMDGPU assembler operand parsing, register alias handling, inline constant selection, literal encoding, and SOP2 opcode encoding for GFX9.
- The test is ABI/binary-tooling-relevant because it pins exact instruction encodings, including register code points and literal placement.

Risks:
- Any change to AMDGPU register numbering, operand validation, alias handling, or SOP2 encoding can break these checks.
- Special operands like `src_scc`, `src_execz`, and `src_vccz` use high encoded values, so parser/encoder regressions may be subtle unless exact-byte checks remain.
- Literal constants require correct extra dword emission and little-endian byte order.

Study notes:
- This chunk is highly systematic: destination variation, first-source variation, second-source variation, and special-register alias coverage are all represented.
- `s_xor_b64` uses even SGPR pair syntax consistently, reinforcing expected 64-bit operand forms.
- The repeated encodings make operand field layout visible: first source, second source, destination/opcode bytes, then optional literal bytes.
