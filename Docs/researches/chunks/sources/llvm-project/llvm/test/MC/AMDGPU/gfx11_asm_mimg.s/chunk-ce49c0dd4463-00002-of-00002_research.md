## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_mimg.s`

Purpose: this visible chunk is an LLVM MC assembler encoding test for AMDGPU GFX11 MIMG image instructions. It verifies that specific `image_store_pck` and `image_atomic_*` assembly forms encode to exact byte sequences shown in `// GFX11:` comments.

Important symbols/configuration:
- `image_store_pck`: tested with packed store data operands, VGPR address operands, scalar/TTMP resource descriptors, `dmask`, image `dim`, and modifiers including `unorm`, `a16`, `glc`, `slc`, `dlc`, and `lwe`.
- Dimensions covered here include `SQ_RSRC_IMG_1D_ARRAY`, `SQ_RSRC_IMG_2D_ARRAY`, and `SQ_RSRC_IMG_2D_MSAA`.
- Atomic instructions tested include `image_atomic_add`, `swap`, `sub`, `smin`, `umin`, `smax`, `umax`, `and`, `or`, `xor`, `inc`, `dec`, and `cmpswap`.
- `tfe` is explicitly tested for atomic instructions, with destination VGPR ranges widened when TFE result data is present.
- `dmask:0x1`, `0x3`, `0x4`, and `0xf` are used to validate component-mask-dependent operand sizing and encoding.

Dependencies/integration role:
- This is a lit/FileCheck-style MC test fragment: the assembler input is paired with expected GFX11 machine-code bytes.
- It depends on LLVM’s AMDGPU assembler accepting symbolic image dimensions, register range syntax such as `v[0:2]`, resource descriptor ranges like `s[16:23]`, and TTMP descriptors like `ttmp[8:15]`.
- The file contributes regression coverage for the GFX11 MIMG instruction encoder, especially operand count/range validation and modifier bit placement.

Risks:
- These tests are byte-exact; any legitimate encoding change, aliasing change, or parser normalization change requires updating expected bytes carefully.
- Atomic `tfe` cases are easy to break because destination VGPR count changes relative to non-`tfe` forms.
- Boundary register cases such as `v255`, `v[253:255]`, `v[254:255]`, and `ttmp[8:15]` are important for catching off-by-one register range handling.
- `cmpswap` has wider data requirements than other atomics; the visible tests cover both `dmask:0x3` and `dmask:0xf` with and without `tfe`.

Study notes:
- The repeated byte pattern shows instruction class/opcode bytes changing by operation while operands and flags occupy later fields.
- `a16` changes the expected encoding for store forms, visible in the third byte changing from `0x20` to `0x21`.
- `tfe` changes the encoded flag byte from `0x04` to `0x24` in the visible atomic cases.
- This chunk is mostly regression data, not executable algorithmic code; the key value is the matrix of operand forms and expected encodings.
