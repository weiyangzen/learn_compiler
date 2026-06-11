## `sources/llvm-project/llvm/test/MC/X86/AVX2-64.s`

This chunk is part of an LLVM MC regression test for x86-64 AVX2 instruction encoding. It verifies that the assembler emits exact byte encodings for several 256-bit integer vector instructions using `FileCheck`-style `// CHECK:` directives.

Important covered instructions include:

- `vpunpckhdq`
- `vpunpckhqdq`
- `vpunpckhwd`
- `vpunpcklbw`
- `vpunpckldq`
- `vpunpcklqdq`
- `vpunpcklwd`
- `vpxor`

The test matrix exercises both memory and register forms, especially with `%ymm7` and `%ymm9`. `%ymm9` is important because it requires extended register encoding and sometimes a 3-byte VEX prefix, visible in encodings such as `[0xc4,0x41,...]`, while many `%ymm7` cases use 2-byte VEX prefixes such as `[0xc5,...]`.

Memory addressing variants include:

- Absolute displacement: `485498096`
- Base-only: `(%rdx)`, `64(%rdx)`
- Base plus index: `64(%rdx,%rax)`
- Base plus scaled index: `-64(%rdx,%rax,4)`, `64(%rdx,%rax,4)`

Dependencies are implicit in LLVM’s MC test infrastructure: this source is intended to be assembled/disassembled by LLVM tools and checked against the emitted textual output and raw encodings. The visible chunk depends on X86 AVX2 instruction definitions, AT&T syntax parsing, ModRM/SIB/displacement encoding, and VEX prefix selection.

Its integration role is regression coverage for LLVM’s x86 assembler backend. The exact byte checks guard against changes in instruction selection tables, operand encoding rules, VEX prefix calculation, register extension bits, and memory-address lowering.

Risks in this area are mostly silent encoding regressions: an instruction may still parse and print correctly while emitting the wrong VEX prefix, ModRM byte, SIB byte, or displacement width/sign. The repeated `%ymm7`/`%ymm9` pairs are useful because they expose boundary behavior between low and high YMM registers.

Study notes: this is not executable program logic; it is specification-by-example for machine-code encoding. When editing nearby tests, preserve the pairing between assembly line and expected encoding, and be careful with whitespace or operand order only insofar as it affects `FileCheck` matching.
