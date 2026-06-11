## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx10_asm_vop2.s`

This chunk is a partial LLVM MC AMDGPU assembly encoding test for GFX10 VOP2-family instructions. It verifies assembler output through `// GFX10:` check comments containing canonical disassembly and exact byte encodings.

Visible coverage centers on half-precision/vector instructions:

- `v_min_f16`: tested in `_e32`, `_e64`, `_sdwa`, and `_dpp` forms.
- `v_ldexp_f16`: tested in `_e32`, `_e64`, `_sdwa`, and `_dpp` forms.
- `v_pk_fmac_f16`: tested in base VOP2 form plus `_dpp`.

Important operand/configuration coverage includes VGPR/SGPR sources such as `v1`, `v255`, `s1`, `s101`, `s103`, `vcc_lo`, `vcc_hi`, `m0`, `exec_lo`, `exec_hi`, `ttmp11`; inline constants like `0`, `-1`, `0.5`, `-4.0`; literal constants like `0xfe0b` and `0x3456`; and destination extremes like `v5` and `v255`.

The chunk also exercises instruction modifiers and subformats:

- E64 modifiers: negation, absolute value, combined negation, and `clamp`.
- SDWA fields: `dst_sel`, `dst_unused`, `src0_sel`, `src1_sel`, byte/word selectors, defaulted fields, `clamp`, negation, and absolute source modifiers.
- DPP controls: `quad_perm`, `row_mirror`, `row_half_mirror`, `row_shl`, `row_shr`, `row_ror`, `row_share`, `row_xmask`, `row_mask`, `bank_mask`, and `bound_ctrl`.
- `v_pk_fmac_f16_dpp` additionally shows default `row_mask:0xf bank_mask:0xf` and a `dpp8:[7,6,5,4,3,2,1,0]` encoding.

Dependencies are implicit in the test format: this file is intended for LLVM’s MC assembler/disassembler test flow with `FileCheck`-style `GFX10` prefixes. The visible chunk does not include the `RUN:` lines, target triple, or assembler invocation, so those should not be assumed from this excerpt alone.

Its integration role is regression coverage for AMDGPU GFX10 instruction encoding and canonical printing. Exact byte arrays make this ABI/binary-tooling-relevant: changes in operand encoding, modifier bits, literal handling, or printed default operands would be caught by the checks.

Risks and maintenance notes: the file is highly mechanical and sensitive to small encoding-table changes. Defaults are important: several inputs omit fields but expect canonical output with explicit defaults, such as SDWA `src0_sel:DWORD` or DPP `bound_ctrl:1`. Some cases intentionally compare source syntax against normalized output, so updating only the assembly line or only the check line can hide or introduce failures. The chunk begins mid-file, so broader opcode ordering and complete instruction coverage cannot be assessed here.
