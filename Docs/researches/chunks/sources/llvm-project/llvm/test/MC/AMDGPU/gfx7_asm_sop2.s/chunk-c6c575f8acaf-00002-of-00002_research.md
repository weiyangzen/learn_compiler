## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx7_asm_sop2.s`

This chunk is an LLVM MC assembler test fragment for AMDGPU GFX7 SOP2 instructions, specifically `s_xor_b64`. It verifies accepted operand forms and exact machine-code encodings through `// CHECK:` expectations.

Important visible instruction forms:

- `s_xor_b64 s[10:11], vcc, s[4:5]`
- `s_xor_b64 s[12:13], s[2:3], s[4:5]`
- `s_xor_b64 tba, s[2:3], s[4:5]`
- `s_xor_b64 tma, s[2:3], s[4:5]`
- `s_xor_b64 ttmp[10:11], s[2:3], s[4:5]`
- `s_xor_b64 vcc, s[2:3], s[4:5]`

The test covers 64-bit scalar register-pair operands and special scalar destinations/sources: `vcc`, `tba`, `tma`, and `ttmp[10:11]`. The `CHECK` lines assert both disassembly spelling and byte-level encodings, for example `encoding: [0x02,0x04,0x8c,0x89]`.

Dependencies are implicit test infrastructure dependencies: LLVM MC assembly/disassembly for AMDGPU and FileCheck-style matching. The chunk itself contains no executable logic, only assembly inputs and expected output comments.

Integration role: this file helps lock down AMDGPU GFX7 SOP2 encoding behavior. Changes to operand parsing, register numbering, special-register aliases, or SOP2 encoding layout would be caught if they alter these emitted encodings or printed forms.

Risks and study notes:

- The initial visible line `s[4:5]` appears to be a continuation from a previous instruction outside this chunk, so this is not a self-contained file view.
- The byte encodings are the most important contract here; even spelling-preserving assembler changes can break this test if register encoding changes.
- Special registers like `vcc`, `tba`, `tma`, and `ttmp` should be studied alongside AMDGPU scalar register encoding rules before modifying related backend tables.
