## `sources/llvm-project/llvm/test/MC/X86/AVX-64.s`

This chunk is the final part of a large LLVM MC X86 assembler/disassembler encoding test for 64-bit AVX instructions. It consists of AT&T-syntax assembly instructions paired with `// CHECK:` expectations for the printed instruction form and exact machine-code byte encoding.

Purpose: validate that LLVM’s X86 MC layer emits the correct VEX-encoded bytes for AVX instructions across register, memory, displacement, SIB, absolute-address, immediate, XMM, and YMM operand forms.

Important visible instruction families include:

- Packed integer shifts: `vpsllw`, `vpsrad`, `vpsraw`, `vpsrld`, `vpsrldq`, `vpsrlq`, `vpsrlw`
- Packed integer subtract/saturating subtract: `vpsubb`, `vpsubd`, `vpsubq`, `vpsubsb`, `vpsubsw`, `vpsubusb`, `vpsubusw`, `vpsubw`
- Packed unpack/shuffle/xor: `vpunpck*`, `vshufpd`, `vshufps`, `vpxor`, `vxorpd`, `vxorps`
- Floating-point approximate/math/compare/test/subtract: `vrcpps`, `vrcpss`, `vrsqrtps`, `vrsqrtss`, `vsqrt*`, `vsub*`, `vucomis*`, `vtest*`, `vptest`
- Rounding and control: `vround*`, `vstmxcsr`, `vzeroall`, `vzeroupper`

Dependencies are implicit test infrastructure: the `// CHECK:` comments are intended for FileCheck-style validation of assembler output. The source itself depends on LLVM’s X86 MC assembler/parser/printer/encoder behavior, but no scripts or build rules are visible in this chunk.

Integration role: this file acts as regression coverage for LLVM’s X86 AVX encoding tables and operand matching. The repeated patterns intentionally exercise high registers such as `%xmm15` and `%ymm9`, lower registers such as `%xmm6` and `%ymm7`, VEX 2-byte versus 3-byte prefix selection, immediate operands, and several x86-64 memory addressing modes like `(%rdx)`, `64(%rdx)`, `64(%rdx,%rax)`, `±64(%rdx,%rax,4)`, and absolute `485498096`.

Risks and maintenance notes:

- Exact byte expectations are brittle by design; any legitimate encoder canonicalization change must update many adjacent checks consistently.
- This chunk starts mid-file, so test run lines, target triple, assembler options, and earlier instruction coverage are not visible.
- The dense generated-looking structure makes manual edits error-prone, especially around VEX prefix bytes, register extension bits, operand order, and immediate placement.
- `vzeroall` and `vzeroupper` are useful simple sentinels at the end because they have short fixed encodings and no operands.

Study notes: read each group as “instruction form plus canonical encoding.” The most useful learning pattern is comparing the same mnemonic across `%xmm6` versus `%xmm15`, `%ymm7` versus `%ymm9`, and memory forms, because those cases expose how VEX prefix fields and ModRM/SIB/displacement bytes change.
