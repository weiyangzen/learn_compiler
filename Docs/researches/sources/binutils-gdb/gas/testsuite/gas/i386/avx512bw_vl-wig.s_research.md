# Research: sources/binutils-gdb/gas/testsuite/gas/i386/avx512bw_vl-wig.s

Source group: `group-000232-fcfc8dd3aaaf`
Grouped report: `Docs/researches/groups/group-000232-fcfc8dd3aaaf_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512bw_vl-wig.s`
Purpose: broad 32-bit GAS coverage for AVX-512BW+VL instructions in the EVEX “WIG” class, meaning the file is checking many opcodes whose EVEX.W bit is not operand-size-selective for these forms.

Important symbols/configuration: `.text` and `_start` only. The file spans a large instruction matrix:
- Unary ops like `vpabsb`, `vpabsw`.
- Arithmetic/packing/saturation ops like `vpadd*`, `vpsub*`, `vpacksswb`, `vpackuswb`.
- Compare-to-mask ops like `vpcmpeqb`, `vpcmpeqw`, `vpcmpgtb`, `vpcmpgtw`, with `%k5{%k7}` / `k5{k7}` destinations.
- Conversion/extend ops like `vpmovsxbw`, `vpmovzxbw`.
- Shuffle/align/immediate ops like `vpalignr`, `vpshufb`, `vpshufhw`, `vpshuflw`, `vpsllw`, `vpsraw`, `vpsrlw`.
- Multiply/min/max/unpack families like `vpmaddwd`, `vpmullw`, `vpmax*`, `vpmin*`, `vpunpck*`.
It tests both AT&T and Intel syntaxes, XMM/YMM VL forms, writemasks, zeroing, register and memory operands, and immediates like `0xab` and `123`.

Dependencies: depends on the i386 assembler’s AVX-512BW+VL opcode tables, EVEX WIG handling, masked-destination parsing, k-register result parsing for compare instructions, compressed-disp8 address scaling, and 32-bit effective-address syntax in both parser modes.

Integration role: this is an exhaustive parser/encoder regression file for GAS’s AVX-512BW+VL surface. The memory operands are chosen to hit compressed displacement boundaries, e.g. `2032/2048`, `4064/4096`, `1016/1024`, and corresponding negative edges, so it likely guards disp8 scaling as much as opcode acceptance.

Risks: the matrix is massive and hand-enumerated, which is good for regression breadth but brittle to maintain. Duplicate-looking lines are often intentional boundary checks, so accidental edits are hard to audit. No negative tests or expected bytes are visible here, so pass/fail criteria depend on unseen `.d`/harness files. The file also validates syntax coverage more than semantic runtime behavior.

Study notes: treat it as a taxonomy of supported AVX-512BW+VL WIG forms in 32-bit mode. The most informative patterns are:
- Every opcode is exercised across XMM and YMM VL widths.
- Most data-producing ops test `{k7}` and `{k7}{z}`.
- Compare ops switch to k-mask destinations.
- Memory operands are selected around EVEX compressed-disp8 cutoffs, which is a key assembler-encoding detail rather than an algorithmic one.
