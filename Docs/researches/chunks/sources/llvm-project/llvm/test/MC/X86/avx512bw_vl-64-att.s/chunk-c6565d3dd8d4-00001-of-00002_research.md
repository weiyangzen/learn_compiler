## `sources/llvm-project/llvm/test/MC/X86/avx512bw_vl-64-att.s`

**Purpose:** This is an LLVM MC assembler regression test for 64-bit x86 AT&T syntax encodings of AVX-512BW + VL instructions. The visible chunk checks that `llvm-mc` emits the expected disassembly text and exact EVEX byte encodings for many XMM/YMM forms.

**Test configuration:** The file is driven by:

```
// RUN: llvm-mc -triple x86_64-unknown-unknown --show-encoding %s | FileCheck %s
```

It depends on LLVM’s test tooling: `llvm-mc` for assembly/encoding and `FileCheck` for validating output. The target triple is fixed to `x86_64-unknown-unknown`.

**Important covered instruction families:** The chunk exercises many AVX-512BW/VL integer vector instructions, including `vpaddb`, `vpaddw`, `vpsubb`, `vpsubw`, saturated add/sub variants, `vpcmpeq*`, `vpcmpgt*`, `vpcmp*`, `vpmax*`, `vpmin*`, `vpmov*`, `vmovdqu8/16`, shifts, packs, shuffles, averages, and ternary-style permutes such as `vpermi2w` / `vpermt2w`.

**Encoding coverage:** The cases deliberately vary high registers (`%xmm17`-`%xmm30`, `%ymm17`-`%ymm30`), mask registers (`{%k1}` through `{%k7}`), zeroing (`{z}`), register/register operands, memory operands, stores, immediates, and broadcast forms like `{1to4}` / `{1to8}`. This stresses EVEX prefix fields, mask bits, vector length bits, opcode maps, ModRM/SIB encoding, immediate placement, and compressed displacement scaling.

**Memory displacement checks:** Many patterns test displacement boundary behavior, especially compressed disp8 limits versus full disp32 fallback. Examples include XMM-sized boundaries such as `2032`, `2048`, `-2048`, `-2064`, YMM-sized boundaries such as `4064`, `4096`, `-4096`, `-4128`, and narrower conversion/broadcast cases like `1016`, `1024`, `508`, `512`, `-512`, `-516`.

**Integration role:** This file protects LLVM’s X86 assembler encoder and printer against regressions in AVX-512BW/VL instruction definitions. Since checks assert exact bytes, failures point to changes in encoding tables, operand parsing, EVEX prefix generation, displacement compression logic, or printed assembly normalization.

**Risks / maintenance notes:** The test is highly mechanical and large, so copy/paste errors are plausible. It also includes formatting variants such as immediates written as decimal and hex (`$171` vs `$0xab`) and operand spacing differences like `vpshufhw $0x7b,(%rcx), %xmm22`; these are useful parser coverage but can make visual review harder. The provided chunk ends mid-check at `// CHECK:  e`, so analysis is limited to the visible partial file.
