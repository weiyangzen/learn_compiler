## `sources/llvm-project/llvm/test/MC/X86/avx512bw_vl-64-att.s`

Purpose: this chunk is an LLVM MC assembler/disassembler regression test for 64-bit AT&T syntax encodings of AVX-512BW/VL X86 instructions. Each test case pairs an assembly instruction with `// CHECK:` expectations for the printed mnemonic/operands and exact machine-code bytes.

Important visible coverage includes:
- Narrowing/move forms: `vpmovwb`, `vpmovswb`, `vpmovuswb`.
- Word/byte arithmetic and unpacking: `vpmulhuw`, `vpmulhw`, `vpmulhrsw`, `vpmaddubsw`, `vpmaddwd`, `vpunpcklbw`, `vpunpckhbw`, `vpunpcklwd`, `vpunpckhwd`.
- Mask-producing tests: `vptestnmw`, `vptestnmb`, including destination `%k` registers and optional merge masks.
- Immediate forms: `vpalignr`, `vdbpsadbw`, `vpslldq`, `vpsrldq`, using decimal and hex immediates such as `$171`, `$123`, `$0xab`, `$0x7b`.
- Broadcast and move aliases/forms: `vpbroadcastb`, `vpbroadcastw`, `vmovdqu16.s`, `vmovdqu8.s`.

Configuration/syntax details visible:
- AT&T operand order is used.
- EVEX masking is tested with `{%kN}` and zeroing `{z}` where applicable.
- Extended vector registers `%xmm17`-`%xmm30` and `%ymm17`-`%ymm30` exercise EVEX high-register encoding fields.
- Memory operands cover base-only `(%rcx)`, SIB addressing like `291(%rax,%r14,8)` / `4660(%rax,%r14,8)`, and signed displacements.
- Displacement-boundary cases are central: e.g. `1016/1024`, `2032/2048`, `4064/4096`, negative counterparts, plus broadcast-specific compressed-displacement boundaries such as `127/128` and `254/256`.

Dependencies/integration role: this is not executable program logic; it is test input for LLVM’s MC layer, normally validated by FileCheck-style `// CHECK:` lines against assembler output/disassembly and emitted encodings. It protects X86 instruction tables, EVEX prefix construction, ModRM/SIB generation, immediate placement, mask bit encoding, and compressed displacement scaling.

Risks:
- Because expected encodings are literal byte arrays, small instruction-table changes can produce noisy failures but are useful for catching ABI/binary-tooling regressions.
- The chunk starts mid-check line (`ncoding:`), so the first visible test is incomplete in this partial view.
- Repeated instruction families make copy/paste errors plausible: wrong mask byte, displacement scale, register extension bit, or immediate byte would silently weaken coverage if CHECK and input were both changed incorrectly.

Study notes:
- Compare paired boundary operands to understand EVEX compressed displacement behavior: values at the scaled disp8 limit use one-byte displacement; just beyond require full 32-bit displacement.
- The `.s` suffix on `vmovdqu16.s` / `vmovdqu8.s` appears in source input while CHECK expects canonical `vmovdqu16` / `vmovdqu8`, so this also tests parser alias/canonicalization behavior.
- Immediate instructions place the immediate byte after ModRM/SIB/displacement bytes, visible in `vpalignr`, `vdbpsadbw`, and dq-shift cases.
