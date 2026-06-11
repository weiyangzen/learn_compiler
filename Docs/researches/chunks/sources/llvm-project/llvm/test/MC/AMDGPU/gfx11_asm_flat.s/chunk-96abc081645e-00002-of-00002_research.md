## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_flat.s`

This chunk is a FileCheck-style MC assembler/disassembler test for AMDGPU GFX11 flat/scratch memory instructions. It verifies that accepted assembly aliases normalize to canonical mnemonics and exact 8-byte encodings.

Purpose:
- Exercises `scratch_load_*` and `scratch_store_*` instruction forms for GFX11.
- Confirms alias handling, such as `scratch_load_sbyte` -> `scratch_load_i8`, `scratch_load_sshort` -> `scratch_load_i16`, `scratch_load_ubyte` -> `scratch_load_u8`, `scratch_store_byte` -> `scratch_store_b8`, and `scratch_store_dwordx4` -> `scratch_store_b128`.
- Checks operand encoding for address VGPR/off operands, data VGPR or VGPR tuples, scalar offset registers, special registers, immediate offsets, and cache modifier flags.

Important symbols/configuration:
- `// GFX11:` comments are expected output checks.
- Encodings are literal byte arrays, e.g. `[0x00,0x00,0x41,0xdc,...]`.
- Tested address operands include `off`, `v1`, `v255`.
- Tested data operands include scalar VGPRs like `v2`, destination VGPRs like `v5`/`v255`, and vector ranges like `v[2:3]`, `v[2:4]`, `v[2:5]`, `v[252:255]`.
- Tested scalar/special offset operands include `null`, `off`, `s2`, `s3`, `s105`, `ttmp15`, `vcc_lo`, `vcc_hi`.
- Offset boundary examples include `offset:-4096`, `offset:-1`, `offset:0`, and `offset:4095`.
- Modifier coverage includes `glc slc dlc`.

Dependencies/integration role:
- Depends on LLVM MC AMDGPU assembler/disassembler behavior and the test runner’s FileCheck matching.
- Integrates into LLVM’s AMDGPU MC regression tests to prevent changes in parsing, alias canonicalization, operand validation, or binary encoding for GFX11 scratch instructions.
- The exact bytes make this ABI/binary-tooling relevant: any encoding drift is treated as a regression.

Risks:
- Large repetitive fixture is prone to copy/paste mistakes in expected encodings.
- Alias coverage means a change in printed canonical names can fail tests even if machine encoding remains valid.
- Boundary offsets and special operands are high-value cases; incorrect sign extension or register-number mapping would be caught here.
- The chunk begins mid-file, so surrounding RUN lines, target triple, and earlier instruction families are not visible.

Study notes:
- Scratch load opcode byte patterns differ by signedness/width: visible examples include `0x41` for `u8`, `0x45` for `i8`, `0x49` for `u16`, and `0x4d` for `i16`.
- Scratch store width variants use distinct opcode bytes: `b8` uses `0x61`, `b16` uses `0x65`, `b32` uses `0x69`, `b64` uses `0x6d`, `b96` uses `0x71`, and `b128` uses `0x75`.
- `null` and `off` are intentionally tested as equivalent in many operand positions.
- VGPR address forms affect scalar offset encoding: the same scalar register has different final bytes between `off` and `v*` address forms.
- Tuple stores verify both register range parsing and high-register edge cases near `v255`.
