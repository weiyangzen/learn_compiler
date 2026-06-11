## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512f.s`

This chunk is a dense assembler acceptance/encoding corpus for AVX-512F in GAS’s i386 testsuite. It is not algorithmic code; it enumerates legal instruction spellings and operand combinations so the assembler can be checked against EVEX-form parsing and encoding rules.

Purpose and visible structure:
- Covers a very broad AVX-512F surface: fused multiply-add/sub variants, gathers/scatters, math ops, moves, permutes/shuffles, compares, integer vector ops, mask-register ops, conversions, compress/expand, insert/extract, and scalar/vector forms.
- Repeats each mnemonic across operand-shape families: register-register, register-memory, memory-store, broadcast memory, immediate-controlled forms, and mask-register forms.
- Comments like `# AVX512F` and `# AVX512F Disp8` label the ISA subset and highlight compressed-displacement boundary cases.

Important symbols/configuration visible in the chunk:
- EVEX mask syntax is exercised heavily: `{k7}`, `{k1}`, and zeroing `{z}`.
- Embedded rounding / SAE modifiers are covered: `{rn-sae}`, `{ru-sae}`, `{rd-sae}`, `{rz-sae}`, `{sae}`.
- Broadcast operands are tested with `dword bcst` and `qword bcst`.
- Immediate-bearing instructions use both hex and decimal literals (`0xab`, `123`) to validate parser handling.
- Multiple register classes appear: `xmm`, `ymm`, `zmm`, general registers like `eax`/`ebp`, and mask registers `k5`/`k6`/`k7`.
- Memory operands stress many addressing modes: simple `[ecx]`, scaled indexed `[esp+esi*8-123456]`, compressed-disp boundary values like `[edx+8128]` vs `[edx+8192]`, negative boundaries like `[edx-8192]` vs `[edx-8256]`, and even short forms at the end like `[bx]`, `[bx+0x40]`, `[bx+0x1234]`.

Dependencies and integration role:
- Depends on GAS understanding Intel-syntax x86 assembly with AVX-512F extensions enabled.
- Integrates as a testsuite input file for `gas/testsuite/gas/i386`, likely paired elsewhere with expected encodings/disassembly checks, but this chunk itself is only the source stimulus.
- The repeated disp8 threshold cases imply dependency on correct EVEX compressed-displacement scaling by element/vector width.

Risks and edge cases this chunk is targeting:
- Encoding bugs around compressed disp8 cutovers are a primary risk; the file repeatedly tests just-inside / just-outside thresholds.
- Parser bugs around masking, zeroing, broadcast, and embedded rounding combinations are another major target.
- Mixed scalar/vector and memory/register forms can expose operand-type table mistakes.
- Gather/scatter addressing with vector index registers (`ymm7`, `zmm7`) and masked memory ops are high-risk encoder paths.
- The final `vaddps zmm0, zmm0, [bx...]` lines appear to probe non-default address-size handling in 16-bit-style addressing, which is easy to mishandle in x86 assemblers.

Study notes:
- Read this as a coverage matrix, not as hand-written “program” logic.
- The `Disp8` comments are especially valuable: they reveal the exact boundary values the test author expects the encoder to treat differently.
- Instruction families are organized by mnemonic blocks; comparing one block to another shows the common EVEX feature schema GAS must support consistently.
- If researching assembler behavior, this chunk is most useful for understanding operand-form coverage and the kinds of regressions the i386 AVX-512F tests are meant to catch.
