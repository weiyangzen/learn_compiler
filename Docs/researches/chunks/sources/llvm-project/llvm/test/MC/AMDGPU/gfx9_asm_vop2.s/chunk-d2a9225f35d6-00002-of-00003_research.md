## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx9_asm_vop2.s`

Partial chunk of an LLVM MC AMDGPU `gfx9` assembler encoding test. It is a dense table of VOP2 instruction forms with `// CHECK:` byte sequences, validating exact machine-code encodings for SDWA and DPP variants.

Purpose: verify assembler parsing and encoding for many VOP2 opcodes, especially operand encoding, SDWA selectors, DPP controls, clamp/neg/abs modifiers, and carry-out forms.

Important visible instruction families include:
- 32-bit integer/logical: `v_ashrrev_i32`, `v_lshlrev_b32`, `v_and_b32`, `v_or_b32`, `v_xor_b32`
- carry arithmetic: `v_add_co_u32`, `v_sub_co_u32`, `v_subrev_co_u32`, `v_addc_co_u32`, `v_subb_co_u32`, `v_subbrev_co_u32`
- 16-bit float/int: `v_add_f16`, `v_sub_f16`, `v_subrev_f16`, `v_mul_f16`, `v_mac_f16`, `v_min_f16`, `v_max_f16`, `v_add_u16`, `v_sub_u16`, `v_subrev_u16`, `v_mul_lo_u16`, shifts
- DPP-only MAC forms: `v_mac_f32_dpp`, `v_mac_f16_dpp`

Key encoding patterns:
- SDWA forms use leading byte `0xf9`; DPP forms use `0xfa`.
- Opcode bytes progress by instruction family, e.g. visible bases include `0x22`, `0x24`, `0x26`, through `0x5e`.
- High register values are explicitly tested with `v255`.
- Scalar and special source operands are encoded: `s1`, `s101`, `flat_scratch_lo/hi`, `vcc_lo/hi`, `ttmp15`, `m0`, `exec_lo/hi`.
- Literal/special source constants are tested where valid: `0`, `-1`, `0.5`, `-4.0`, `src_vccz`, `src_execz`, `src_scc`.
- Carry instructions include explicit `vcc` destination/source carry operands.

Important SDWA configuration:
- `dst_sel`: `BYTE_0..BYTE_3`, `WORD_0`, `WORD_1`, `DWORD`
- `dst_unused`: `UNUSED_PAD`, `UNUSED_SEXT`, `UNUSED_PRESERVE`
- `src0_sel` / `src1_sel`: byte/word/dword selectors
- `sext(vN)` maps to selector byte `0x0e`.
- Omitted `dst_sel` with `dst_unused:UNUSED_PAD` behaves like `DWORD`; omitted `dst_unused` with `dst_sel:DWORD` visibly encodes as `UNUSED_PRESERVE`.
- Floating-point SDWA forms test `-vN` and `|vN|`, reflected in source selector modifier bytes such as `0x16` and `0x26`.
- `clamp` is tested on arithmetic/floating forms and changes the SDWA control byte from `0x06` to `0x26`.

Important DPP configuration:
- `quad_perm:[0,1,2,3]` encodes as `0xe4`; reverse `[3,2,1,0]` as `0x1b`.
- Row/wave controls tested include `row_mirror`, `row_half_mirror`, `row_bcast:15/31`, `wave_shl/rol/shr/ror`, `row_shl/shr/ror`.
- `row_mask` and `bank_mask` are varied through `0x0`, `0x1`, `0x3`, `0xf`.
- Omitting `row_mask` while specifying `bank_mask:0x0` visibly defaults row mask to `0xf`; omitting `bank_mask` while specifying `row_mask:0x0` defaults bank mask to `0xf`.
- `bound_ctrl:0` sets the visible DPP control byte bit pattern `0x08`.
- Floating DPP forms test neg/abs source modifiers with visible control bits `0x10`, `0x20`, `0x40`, `0x80`.

Dependencies/integration role: this is test data for LLVM’s MC layer and FileCheck-style validation. The chunk itself contains no implementation logic, but it anchors assembler/disassembler ABI-level behavior by asserting exact bytes for AMDGPU gfx9 instruction encodings.

Risks/study notes:
- The file is highly repetitive and likely generated or table-driven; manual edits are error-prone.
- The chunk starts and ends mid-file, so RUN lines, target triples, and surrounding context are not visible.
- Encoding defaults are important regression targets; changing parser defaults for SDWA/DPP operands would break many checks at once.
- Useful study path: compare one SDWA and one DPP instruction family byte-by-byte, then track which byte changes for destination register, source register, selector, clamp, row/bank mask, and neg/abs modifiers.
