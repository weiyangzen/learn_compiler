## `sources/llvm-project/llvm/test/MC/X86/AVX-64.s`

**Purpose:** LLVM MC regression test for 64-bit x86 AVX instruction assembly encodings. It runs:

```
// RUN: llvm-mc -triple x86_64-unknown-unknown --show-encoding %s | FileCheck %s
```

The visible chunk checks that `llvm-mc` prints expected AVX mnemonics and exact byte encodings for many operand forms.

**Important content:** The file is assembly plus `FileCheck` expectations, not implementation code. It covers many AVX instructions including arithmetic/logical ops (`vaddpd`, `vaddps`, `vand*`, `vdiv*`, `vmax*`, `vmin*`), compare/convert ops (`vcmpeq*`, `vcvt*`, `vcvtt*`), blend/dot-product/extract/insert ops, broadcasts, loads/stores, mask moves, and move variants. Tests intentionally vary:

- XMM vs YMM widths.
- Low and high registers such as `%xmm6`, `%xmm15`, `%ymm7`, `%ymm9`, `%r13d`, `%r15`.
- Memory forms: absolute displacement `485498096`, base-only `(%rdx)`, displacement `64(%rdx)`, base+index `64(%rdx,%rax)`, scaled index `±64(%rdx,%rax,4)`.
- Register-register and memory-register operand order in AT&T syntax.
- Immediate operands such as `$0`.

**Dependencies:** Depends on LLVM’s lit-style test runner, `llvm-mc`, `FileCheck`, and the X86 MC assembler/encoding tables. The target triple is fixed to `x86_64-unknown-unknown`, so encodings are specifically 64-bit mode.

**Integration role:** This file anchors binary-tooling behavior for AVX instruction encoding. It verifies VEX prefix selection, opcode bytes, ModRM/SIB/displacement encoding, register extension bits for high registers, immediate placement, and load/store operand direction. Changes to X86 instruction definitions, operand matching, register encoding, or assembler aliases can surface here as exact byte diffs.

**Risks:** The test is exact and highly repetitive, so small intentional encoding or printer changes can cause broad failures. Some visible mnemonics use suffix forms like `vcvtpd2dqx`, `vcvtpd2dqy`, `vcvtpd2psx`, and `vcvtpd2psy`, while checks may expect canonical printed mnemonics such as `vcvtpd2dq` or `vcvtpd2ps`; these alias/canonicalization cases are important and fragile. Because this is only bytes `0-262144`, the file continues beyond the visible truncated `vmovnt...` line, so conclusions should not assume complete instruction coverage.

**Study notes:** Read each block as a pattern matrix: one instruction family is tested across operand width, register number, and addressing mode. The key learning value is how AVX encodings differ between 2-byte VEX (`0xc5`) and 3-byte VEX (`0xc4`) forms, especially when high registers or extra prefix fields are required. For debugging failures, compare the expected byte list against VEX prefix fields, opcode, ModRM, SIB, displacement, and trailing immediate in that order.
