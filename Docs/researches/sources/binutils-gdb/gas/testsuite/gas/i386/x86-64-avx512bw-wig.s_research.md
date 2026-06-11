# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512bw-wig.s

Source group: `group-000242-5b5c5e6f853f`
Grouped report: `Docs/researches/groups/group-000242-5b5c5e6f853f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512bw-wig.s`
- Purpose: broad 64-bit AVX512BW test covering many byte/word vector instructions, especially forms where EVEX width behavior or immediate/memory encoding details matter.
- Important symbols/config: `_start`, `.text`, `.intel_syntax noprefix`; instructions span arithmetic, comparisons to mask registers, pack/unpack, shifts, shuffles, multiply/average, sign/zero extension, and insert/extract operations.
- Coverage focus: `zmm` vector operations dominate, with maskable destinations, memory operands, immediate forms, and special scalar-register interactions for `vpextr*`/`vpinsr*`. Some instructions take `xmm` shift counts or `ymm` sources for widening moves, which stresses mixed-width operand rules.
- Encoding cases under test: many disp8 boundaries are explicit (`8128`/`8192`, `-8192`/`-8256`, `2032`/`2048`, `4064`/`4096`, byte/word store edges like `127`/`128`, `254`/`256`), plus immediate-byte handling (`$0xab`, `123`) and mask outputs (`%k5`/`k5`) for compare instructions.
- Dependencies/integration: depends heavily on GAS EVEX operand typing, disp8 compression rules by element size, immediate parsing, GPR/XMM mixed operand validation, and syntax-mode parity.
- Risks: because the file mixes many unrelated AVX512BW instruction classes, failures may be noisy and not obviously localized; also, several forms are only spot-checked once, so missing mirror cases are possible.
- Study notes: this is the densest AVX512BW matrix here. A practical way to read it is by subfamilies: unary ops, ternary vector ops, compares-to-mask, insert/extract, widening moves, then shift/shuffle immediates and variable-count forms.
