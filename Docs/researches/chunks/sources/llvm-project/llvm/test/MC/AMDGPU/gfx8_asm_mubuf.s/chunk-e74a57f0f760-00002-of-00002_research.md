## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx8_asm_mubuf.s`

This chunk is a partial LLVM MC assembler test for AMDGPU GFX8 MUBUF instructions. It consists of assembly instructions paired with `// CHECK:` FileCheck expectations that verify both canonical disassembly text and exact 8-byte machine encodings.

Purpose: validate encoding and printed syntax for many `buffer_store_*` and cache-control MUBUF instructions on GFX8. The visible chunk covers stores such as `buffer_store_dwordx2`, `buffer_store_dwordx3`, `buffer_store_dwordx4`, `buffer_store_format_d16_*`, `buffer_store_format_*`, `buffer_store_lds_dword`, `buffer_store_short`, plus `buffer_wbinvl1` and `buffer_wbinvl1_vol`.

Important symbols/configuration:
- Instruction operands exercise VGPR data sources like `v1`, `v[1:2]`, `v[1:3]`, `v[1:4]`, and upper-bound ranges such as `v[252:255]`.
- Address operand forms include `off` and `v0` with `idxen` or `offen`.
- Resource descriptors use SGPR ranges such as `s[12:15]`, `s[16:19]`, `s[96:99]`, and `ttmp[8:11]`.
- Scalar data operands include normal SGPRs, special registers, inline constants, and source modifiers: `s4`, `s101`, `m0`, `exec_lo/hi`, `vcc_lo/hi`, `flat_scratch_lo/hi`, `tba_*`, `tma_*`, `ttmp11`, `src_vccz`, `src_execz`, `src_scc`, `-1`, `0`, `0.5`, `-4.0`.
- Offset behavior is tested at omitted/default offset, explicit `offset:0`, small offset `offset:7`, and max visible 12-bit offset `offset:4095`.
- Cache/control flags include `glc`, `slc`, and for LDS stores the required `lds` marker.

Dependencies and integration role: this file is consumed by LLVM’s lit/FileCheck-based MC tests. The source depends on the AMDGPU assembler accepting these mnemonics and operands, and on the disassembler/printer emitting the exact normalized forms shown in `CHECK` lines. The byte arrays are ABI/binary-tooling relevant because they pin the architectural encoding expected from the assembler.

Risks:
- The test is highly repetitive; a single copied encoding byte error can silently encode the wrong field while looking structurally plausible.
- Canonicalization matters: explicit `offset:0` is expected to print like the no-offset form for several instructions, so printer changes can break checks even when binary encoding is unchanged.
- Special-register and inline-constant encodings are densely tested; changes to register numbering, aliases, or operand class parsing could cause broad failures.
- This chunk begins mid-file, so target triples, RUN lines, and earlier instruction families are not visible here.

Study notes:
- The third/fourth encoding bytes distinguish opcode families, e.g. `0x78/0xe0` for `buffer_store_dwordx3`, `0x7c/0xe0` for `dwordx4`, `0x30/0xe0` for `format_d16_x`, and `0xf5/0xe0` for `buffer_store_lds_dword`.
- `glc` visibly changes the second byte from `0x0f` to `0x4f`; `slc` changes the opcode byte pair, e.g. `0x78,0xe0` to `0x7a,0xe0`.
- Descriptor SGPR ranges affect the seventh byte, while scalar source/special operands affect the eighth byte.
- Upper VGPR range tests confirm boundary encoding for multi-register stores near `v255`.
