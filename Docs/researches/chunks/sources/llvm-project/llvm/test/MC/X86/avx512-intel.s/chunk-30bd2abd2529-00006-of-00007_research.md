## `sources/llvm-project/llvm/test/MC/X86/avx512-intel.s` (chunk)

This chunk is a golden-encoding regression test for LLVM’s X86 MC assembler in Intel syntax, focused on AVX-512/EVEX forms. Each instruction is written once in source form and paired with `// CHECK:` lines that assert the normalized disassembly text and exact emitted bytes.

Important visible coverage:
- EVEX feature combinations: opmask registers `k1`-`k7`, zero-masking `{z}`, broadcast memory forms like `{1to8}` / `{1to16}`, SAE/rounding decorators like `{sae}` and `{rn-sae}` / `{ru-sae}` / `{rd-sae}` / `{rz-sae}`, and immediate controls.
- Addressing/disp boundary cases: many instructions test compressed-disp edges and overflow fallbacks, e.g. `+8128/+8192`, `-8192/-8256`, `+1016/+1024`, `-1024/-1032`, `+508/+512`, `-512/-516`, plus scaled-index forms like `[rax + 8*r14 + 4660]`.
- Broad instruction families: arithmetic/logical (`vpsub*`, `vpxor*`, `vsub*`), compare/test (`vptestm*`, `vucomis*`), shifts/rotates (`vpsll*`, `vpsra*`, `vprol*`, `vpror*`), permute/shuffle/unpack (`vshuf*`, `vperm*`, `vpermt2*`, `vunpck*`, `valignq`), transcendental/rounding/fixup (`vrcp14*`, `vrsqrt14*`, `vsqrt*`, `vrndscale*`, `vscalef*`, `vfixupimm*`), conversions (`vcvt*usi*`, `vcvtt*2usi`, `vcvtt*2udq`), compress/extract/moves, and mask-register ops (`kandw`, `kmovw`, `kshift*`, etc.).
- Narrowing move/store encodings: extensive `vpmov*` coverage checks both register-destination and memory-store forms across byte/word/dword/qword truncating, signed-saturating, and unsigned-saturating variants.

Dependencies and integration role:
- The visible test format depends on LLVM’s MC test harness conventions: assembly input plus `FileCheck`-style comments. Even though RUN lines are not in this chunk, the chunk clearly serves as an encoder/disassembler regression oracle for `llvm-mc`/X86 backend behavior.
- It exercises ABI/binary-tooling-relevant behavior directly: exact opcode bytes, EVEX prefix bits, masking/broadcast semantics, and displacement encoding choices.

Risks:
- The file is highly repetitive and therefore prone to copy/paste mistakes where mnemonic, operand form, and byte string drift out of sync.
- Because this chunk is almost entirely positive golden tests, failures may be hard to localize to parser vs encoder vs pretty-printer without companion negative tests or generator tooling.
- The chunk begins with a broken-looking `ECK:` fragment, which is likely chunk truncation rather than source content, but it is a reminder that line-local context matters when auditing these tests.

Study notes:
- Read these cases as an EVEX encoding matrix: same mnemonic repeated across masking, broadcast, register-vs-memory, and boundary displacement forms.
- The displacement pairs are especially valuable because they reveal when LLVM expects compressed displacement versus full displacement encoding.
- The mask-register instructions near the end are a separate non-EVEX sub-area and help show that this file mixes AVX-512 vector forms with AVX-512 predicate-register ISA coverage in one Intel-syntax test surface.
