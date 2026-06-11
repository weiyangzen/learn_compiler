## `sources/llvm-project/llvm/test/MC/X86/AVX2-64.s`

This is an LLVM MC assembler regression test for x86-64 AVX2 instruction encodings. The `RUN` line invokes:

```sh
llvm-mc -triple x86_64-unknown-unknown --show-encoding %s | FileCheck %s
```

The test verifies that `llvm-mc` parses AT&T-syntax AVX2 instructions and emits the exact expected instruction bytes, checked by adjacent `// CHECK:` lines.

Important visible coverage includes broad AVX2 integer/vector instruction families: broadcasts (`vbroadcasti128`, `vpbroadcast{b,w,d,q}`, `vbroadcastss/sd`), lane extraction/insertion (`vextracti128`, `vinserti128`), non-temporal/vector moves (`vmovntdqa`, `vpmaskmov{d,q}`), blends/permutations (`vpblendd`, `vpblendvb`, `vpblendw`, `vperm*`), arithmetic/logical ops (`vpadd*`, `vpsub*`, `vpand`, `vpandn`, `vpor`), comparisons/min/max (`vpcmpeq*`, `vpcmpgt*`, `vpmin*`, `vpmax*`), multiply/madd ops, sign/zero extension moves, shifts including immediate/vector-count forms, and unpack/shuffle instructions.

The main “symbols” here are instruction mnemonics and operand forms rather than program identifiers. The test deliberately varies:

- Low and high vector registers, especially `%ymm7` versus `%ymm9`, plus `%xmm6` and `%xmm15`.
- Register-only, absolute-memory, base-only, base+index, and base+index+scale addressing.
- Positive and negative 8-bit displacements such as `64(...)` and `-64(...)`.
- 32-bit absolute displacement `485498096`, encoded as little-endian bytes `f0 1c f0 1c`.
- Immediate operands, mostly `$0`, for instructions requiring imm8 controls.
- Two-byte versus three-byte VEX encodings, visible in prefixes such as `0xc5` and `0xc4`.

Dependencies are LLVM’s test infrastructure: `llvm-mc` provides parsing/encoding, and `FileCheck` validates exact textual output and byte arrays. The `-triple x86_64-unknown-unknown` configuration is central because register availability, addressing modes, and encoding choices are target-mode dependent.

Its integration role is ABI/binary-tooling relevant: this file protects the X86 MC layer’s machine-code encoding for AVX2 in 64-bit mode. Changes to X86 instruction definitions, operand matching, VEX prefix emission, ModRM/SIB handling, immediate encoding, or register-number extension bits can break these checks.

Risks and study notes:

- The file is highly repetitive and likely generated; manual edits are error-prone.
- Exact byte checks make it good at catching encoding regressions but brittle if LLVM intentionally changes assembly-printing format.
- The visible chunk ends mid-test at `vpunpckhdq 64(%rdx), %ymm7, %ymm7`, so later coverage is unavailable here.
- When studying failures, compare the mnemonic, operand order, VEX prefix bytes, ModRM/SIB bytes, displacement width, and trailing immediate byte separately.
