## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx10_asm_vopc.s`

This chunk is a large AMDGPU MC assembly regression test for GFX10 VOPC compare instructions. It verifies exact machine-code encodings and mode-specific operand legality for wave64 versus wave32 predicate destinations.

Important visible symbols and conventions:
- `W64` / `W32` check prefixes validate successful encodings.
- `W32-ERR` / `W64-ERR` validate rejected operand forms with `:[[@LINE-2]]` line-relative diagnostics.
- Predicate destinations are mode-sensitive:
  - `vcc` is accepted in `W64` paths and rejected in `W32` paths.
  - `vcc_lo` is accepted in `W32` paths and rejected in `W64` paths.
- Operand coverage includes VGPRs (`v1`, `v[1:2]`, `v255`, `v[254:255]`), SGPRs (`s1`, `s[2:3]`, `s101`, `s[100:101]`), special registers (`vcc`, `vcc_lo`, `vcc_hi`, `exec`, `exec_lo`, `exec_hi`, `m0`), inline constants (`0`, `-1`, `0.5`, `-4.0`), and literal immediates (`0xaf123456`, `0x3f717273`, `0xfe0b`, `0x3456`).
- Literal immediates are checked as `0xff` source selectors followed by little-endian 32-bit literal bytes.

Instruction families covered in this visible chunk include:
- 64-bit signed/unsigned compares: `v_cmp_{f,lt,eq,le,gt,ne,ge,t}_{i64,u64}`.
- `v_cmp_class_f64`.
- 16-bit unsigned compares: `v_cmp_{lt,eq,le,gt,ne,ge}_u16`.
- 32-bit unsigned compares: `v_cmp_{f,lt,eq,le,gt,ne,ge,t}_u32`.
- 16-bit floating compares including ordered/unordered and negated predicates: `v_cmp_{f,lt,eq,le,gt,lg,ge,o,u,nge,nlg,ngt,nle,neq,nlt,tru}_f16`.

Dependencies are LLVM’s MC test infrastructure: the assembly is intended for `llvm-mc`-style AMDGPU parsing/encoding and `FileCheck`-style validation, though the actual `RUN:` lines are not visible in this chunk.

Integration role: this file guards AMDGPU assembler behavior for GFX10 VOPC encoding tables, operand classes, literal handling, and wave32/wave64 predicate-register legality. It is especially useful when changing AMDGPU TableGen instruction definitions, operand matchers, or MC validation rules.

Risks and study notes:
- The file is highly repetitive and likely generated; manual edits risk inconsistent coverage or stale byte encodings.
- `[@LINE-2]` diagnostics are fragile: inserting lines between an instruction and its expected error can silently break intent.
- Exact byte checks are ABI/tooling-relevant because they lock assembler output, not just parser acceptance.
- Do not treat the `W32-ERR`/`W64-ERR` lines as redundant; they assert that the opposite wave mode rejects otherwise encodable instructions.
