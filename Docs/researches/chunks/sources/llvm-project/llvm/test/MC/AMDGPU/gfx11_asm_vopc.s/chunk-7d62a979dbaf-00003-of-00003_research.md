## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vopc.s`

Partial LLVM MC AMDGPU assembler test for GFX11 VOPC compare instructions. This chunk validates parsing, operand legality, canonical disassembly names, and exact binary encodings for many `v_cmp_*_e32` forms under wave32 vs wave64 modes.

Important visible symbols and configurations:
- Check prefixes: `W32`, `W64`, `W32-ERR`, `W64-ERR`.
- Mode-sensitive destination operands:
  - `vcc_lo` is accepted in `W32` and rejected in `W64`.
  - `vcc` is accepted in `W64` and rejected in `W32`.
- Instruction families covered here include:
  - floating compare true/unordered/ordered forms: `v_cmp_t_f16/f32/f64`, `v_cmp_tru_f16/f32/f64`, `v_cmp_u_f16/f32/f64`, visible tail of `v_cmp_o_f64`.
  - integer compare true forms: `v_cmp_t_i32/i64`, `v_cmp_t_u32/u64`.
- Aliasing/canonicalization is tested: `v_cmp_tru_*` is expected to disassemble as `v_cmp_t_*_e32` for true compare cases.
- Operand classes exercised:
  - VGPRs: `v1`, `v255`, pairs like `v[1:2]`, `v[254:255]`.
  - half-register selectors for f16: `.l`, `.h`.
  - SGPRs and SGPR pairs: `s1`, `s105`, `s[2:3]`, `s[104:105]`.
  - special scalar sources: `vcc_lo`, `vcc_hi`, `vcc`, `ttmp15`, `ttmp[14:15]`, `m0`, `exec_lo`, `exec_hi`, `exec`, `null`, `src_scc`.
  - inline/immediate literals: `-1`, `0.5`, `0xfe0b`, `0xaf123456`.
- Encodings are checked byte-for-byte, including literal-extension encodings for 32-bit immediate operands.

Dependencies and integration role:
- This is a FileCheck-style assembler/disassembler regression test consumed by LLVM’s MC test infrastructure.
- It depends on AMDGPU target operand parsing, VOPC instruction definitions, GFX11 encoding tables, wavefront-size mode handling, and diagnostic emission for illegal operand/mode combinations.
- The test is ABI/binary-tooling relevant because it locks exact instruction bytes and accepted assembly syntax for object emission/disassembly.

Risks:
- High duplication means edits are prone to inconsistent expected encodings or wrong `LINE` offsets.
- Mode gating is central; accidentally accepting `vcc_lo` in wave64 or `vcc` in wave32 would be caught here.
- Literal operands such as `0xfe0b` and `0xaf123456` verify trailing literal bytes; endian/order mistakes would silently break binary compatibility without these checks.
- The chunk begins mid-file, so run lines, target triples, and full mode setup are not visible here.

Study notes:
- Treat each block as a matrix over instruction type, destination mask width, source operand class, and expected encoding.
- For f16, watch `.l`/`.h` source modifiers: they affect encoded source bits, visible in byte changes such as `0x1e` vs `0x1f` and `0x10` vs `0x11`.
- The recurring `operands are not valid for this GPU or mode` diagnostics are intentional negative tests, not failures in the test source.
- When modifying AMDGPU VOPC parsing or encoding, this file is a dense regression anchor for GFX11 e32 compare forms.
