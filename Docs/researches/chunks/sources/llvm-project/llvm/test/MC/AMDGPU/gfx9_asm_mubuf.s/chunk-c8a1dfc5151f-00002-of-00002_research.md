## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx9_asm_mubuf.s`

This chunk is an LLVM MC assembler/disassembler test fragment for AMDGPU GFX9 MUBUF instructions. It verifies that textual AMDGPU buffer-store/cache-control assembly forms assemble to exact 8-byte encodings, using `// CHECK:` FileCheck-style expectations.

Important covered instruction families include `buffer_store_dword`, `buffer_store_dwordx2/x3/x4`, `buffer_store_format_*`, `buffer_store_format_d16_*`, `buffer_store_short`, `buffer_store_short_d16_hi`, `buffer_store_lds_dword`, `buffer_wbinvl1`, and `buffer_wbinvl1_vol`. The chunk begins mid-token with `yte_d16_hi`, so the first visible line is incomplete and should be treated as continuation from an unavailable earlier chunk.

The test matrix exercises operand encoding for:
- VGPR data operands: `v1`, `v255`, and vector ranges like `v[1:2]`, `v[252:255]`.
- Address operands: `off`, `v0` with `idxen` or `offen`.
- Resource descriptors: `s[12:15]`, `s[16:19]`, `s[96:99]`, `ttmp[12:15]`.
- Scalar offset/source operands: SGPRs, special registers, inline constants, and condition sources such as `exec_hi`, `flat_scratch_lo`, `m0`, `src_execz`, `src_scc`, `vcc_lo`, `ttmp15`, `-1`, `0`, `0.5`, `-4.0`.
- Optional modifiers: `offset:0`, `offset:7`, `offset:4095`, `glc`, `slc`, `lds`, `idxen`, `offen`.

Dependencies are implicit LLVM lit/FileCheck infrastructure and the AMDGPU MC backend capable of parsing GFX9 MUBUF syntax. The visible source contains no run lines or target configuration, so the actual invocation and check prefixes must be defined earlier in the file.

Integration role: this is regression coverage for AMDGPU assembler encoding stability. It locks down opcode bytes, offset field encoding, cache modifier bits, scalar operand number encoding, descriptor register encoding, and edge register ranges near the VGPR limit.

Risks and maintenance notes:
- The file is highly repetitive and generated-looking; manual edits risk inconsistent instruction/check pairs.
- `offset:0` is expected to print canonically without `offset:0` in several checks, so canonicalization behavior is part of the test.
- Boundary values matter: `offset:4095` appears to test the maximum visible immediate offset, while high VGPR ranges test register-range encoding limits.
- Any AMDGPU register alias, inline constant, or MUBUF encoding change can break many lines at once.

Study notes: read this as a data-driven encoding table, not executable logic. Compare the varying bytes across otherwise identical cases to learn which encoding fields correspond to opcode, offset, cache modifiers, descriptor SGPR base, VGPR data base, and scalar offset operand.
