## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx7_asm_mimg.s`

This chunk is a dense MC/FileCheck regression matrix for GFX7 AMDGPU MIMG instructions. It validates that many `image_sample_*` and `image_store*` assembly spellings assemble to exact 8-byte encodings and round-trip to canonical textual form in `// CHECK:` lines.

Important visible coverage:
- Large mnemonic families are exercised: `image_sample_c_d_cl`, `_o`, `image_sample_c_l`, `_lz`, `_o`, `image_sample_cd*`, `image_sample_cl*`, `image_sample_d*`, `image_sample_l*`, `image_sample_lz*`, `image_sample_o`, plus `image_store`, `image_store_mip`, `image_store_mip_pck`, and `image_store_pck`.
- Operand variation is a core theme: VGPR destinations like `v5`, `v[5:6]`, `v[5:8]`; coordinate/source VGPR tuples like `v1`, `v[1:2]`, `v[1:10]`; resource/sampler SGPR tuples like `s[8:15]`, `s[12:19]`, `s[96:103]`, and `ttmp[...]`.
- Modifier bits are systematically toggled: `dmask`, `da`, `glc`, `lwe`, `slc`, `unorm`, and `tfe`.
- `dmask:0x0` is intentionally checked for canonical printing without an explicit `dmask` in the `CHECK` text, while nonzero masks are preserved.
- Encodings show which byte positions change for opcode family, mask, modifier bits, VGPR base, and SGPR tuple base.

Dependencies and integration role:
- Depends on LLVM’s AMDGPU MC assembler/disassembler path and FileCheck-style test conventions visible in the `// CHECK:` lines.
- Serves as backend ABI/binary-tooling protection: if opcode tables, operand encoders, register-class handling, or pretty-printing change, this file should catch byte-level regressions for GFX7 image instructions.

Risks visible from the chunk:
- The file is highly repetitive and table-like, so accidental drift between instruction text and expected encoding is easy during manual edits.
- Coverage is broad for valid encodings, but this chunk is almost entirely positive testing; invalid forms, rejected operand widths, and diagnostics are not visible here.
- Because many variants differ by one byte or one modifier bit, refactors in opcode definitions can silently break many cases if this matrix is not kept synchronized.

Study notes:
- Read each block as a controlled delta: one mnemonic family stays fixed while one field changes.
- Track patterns across encodings: low bytes often reflect `dmask`/modifier changes, later bytes reflect register tuple bases.
- `tfe` cases widen the destination VGPR range in the assembly syntax and also flip the opcode byte in the encoding, making them useful landmarks.
- Store-family tests mirror the sample-family strategy, but focus on data VGPR tuple width vs. `dmask` and resource tuple selection.
