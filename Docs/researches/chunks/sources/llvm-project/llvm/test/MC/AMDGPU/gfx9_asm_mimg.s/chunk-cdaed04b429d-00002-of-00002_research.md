## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx9_asm_mimg.s`

This chunk is a generated-style LLVM MC regression test for AMDGPU GFX9 MIMG image instructions. It verifies that many `image_sample*` and `image_store*` assembly forms parse and encode to exact 8-byte machine encodings shown in `// CHECK:` comments.

Important visible instruction families include `image_sample_c_*`, `image_sample_cd*`, `image_sample_d*`, `image_sample_l*`, `image_sample_lz*`, `image_sample_o`, plus store forms `image_store`, `image_store_mip`, `image_store_mip_pck`, and `image_store_pck`. The tests exercise VGPR destinations/data operands such as `v5`, `v252`, `v[5:8]`, address VGPR ranges like `v[1:8]` and high registers, resource SGPR ranges like `s[8:15]`, `s[92:99]`, `ttmp[8:15]`, and sampler SGPR ranges such as `s[12:15]` or `ttmp[12:15]`.

The configuration surface under test is mostly MIMG operand modifiers and bitfields: `dmask` values from `0x0` through sparse component masks, `a16`, `d16`, `da`, `glc`, `lwe`, `slc`, `tfe`, and `unorm`. The checks confirm canonical printed forms too; for example `dmask:0x0` is expected to print without an explicit `dmask` in several cases.

Dependencies are LLVM’s MC assembler/test infrastructure and FileCheck-style `CHECK` comments. The chunk itself does not show `RUN:` lines, so the exact invocation and target feature flags are outside this partial view.

Integration role: this is binary-tooling-relevant coverage for the AMDGPU assembler encoder. The exact byte arrays lock down opcode selection, register field encoding, modifier bits, scalar/vector register-bank handling, and operand-printing normalization for GFX9 image memory instructions.

Risks and study notes: the test is broad but highly repetitive, so generated updates can accidentally preserve patterns while missing semantic validation gaps. Many vector-range-length variants encode identically when the starting register is the encoded field, which is useful for parser coverage but does not by itself prove operand-width diagnostics. This visible chunk is positive-only; malformed operands, illegal modifiers, and feature-gating behavior are not covered here.
