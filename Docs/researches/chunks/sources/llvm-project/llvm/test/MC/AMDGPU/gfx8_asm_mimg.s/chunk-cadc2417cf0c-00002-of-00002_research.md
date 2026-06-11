## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx8_asm_mimg.s`

This chunk is a large AMDGPU GFX8 MC assembler encoding test for MIMG image instructions. It consists of assembly instructions paired with `// CHECK:` expectations that verify the printed mnemonic/operands and exact 8-byte machine encodings.

Important visible instruction families include many `image_sample*` variants (`image_sample_c_d_cl`, `_o`, `_l`, `_lz`, `_cd`, `_cl`, `_d`, `_l`, etc.) plus store forms: `image_store`, `image_store_mip`, `image_store_mip_pck`, and `image_store_pck`. The tests exercise operand forms using VGPRs (`v5`, `v[5:8]`, high registers like `v252`), SGPR resource/sampler ranges (`s[8:15]`, `s[12:15]`, `s[96:99]`), and temporary trap registers (`ttmp[4:11]`, `ttmp[8:11]`).

The key configuration surface is instruction modifier encoding: `dmask` values from `0x0` through `0xf`, `d16`, `da`, `glc`, `lwe`, `slc`, `unorm`, and `tfe`. Visible patterns show `dmask` occupying low bits of the second byte, `unorm` adding `0x10`, `glc` adding `0x20`, `da` adding `0x40`, `d16` setting the final byte to `0x80`, `slc` changing the high opcode/control byte (`f0` to `f2` or `f1` to `f3`), and `lwe` changing the opcode byte by `+0x02`. `tfe` changes the opcode/control byte for sample results and requires a wider destination register range in the tested forms.

The file depends on LLVM’s MC test infrastructure and FileCheck-style `CHECK:` comments. Its integration role is regression coverage for the AMDGPU assembler/disassembler encoding tables: any change in operand parsing, register-class acceptance, modifier bit placement, or MIMG opcode assignment will surface as a byte mismatch.

Risks are mostly maintenance-related. The test is highly repetitive and exact-byte sensitive, so bulk regeneration or hand edits can silently introduce copy/paste mistakes. Some cases intentionally check normalized printing, such as `dmask:0x0` being omitted in expected output. The chunk starts mid-file, so earlier run lines, target triples, and surrounding context are not visible here.

Study notes: compare variants by holding operands constant and watching one modifier at a time. The store instructions are especially compact examples of `unorm` plus `dmask` packing, while sample variants show how opcode families differ for clamp, compare, derivative, LOD, offset, and zero-LOD forms.
