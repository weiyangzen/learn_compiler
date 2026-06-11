# Research: sources/binutils-gdb/gas/testsuite/gas/i386/avx512f_vl-wig.s

Source group: `group-000235-f54f2d5d0a08`
Grouped report: `Docs/researches/groups/group-000235-f54f2d5d0a08_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512f_vl-wig.s`
Purpose: Extensive 32-bit GAS tests for AVX-512F+VL “WIG” conversion/move-extension instructions, covering sign-extend and zero-extend families across `xmm` and `ymm` destinations.

Important symbols/configuration:
- Instruction families: `vpmovsxbd`, `vpmovsxbq`, `vpmovsxwd`, `vpmovsxwq`, `vpmovzxbd`, `vpmovzxbq`, `vpmovzxwd`, `vpmovzxwq`.
- Both register-source and memory-source forms are exercised, with masked `{%k7}` and zero-masked `{%k7}{z}` destination variants.
- Addressing coverage is deliberate: base-only `(%ecx)`, scaled-index negative displacement, and pairs of `Disp8` boundary values versus just-outside-boundary values like `508/512`, `1016/1024`, `2032/2048`, and matching negative offsets.
- Intel syntax section mirrors AT&T coverage and makes memory operand sizes explicit (`WORD PTR`, `DWORD PTR`, `QWORD PTR`, `XMMWORD PTR`), which helps verify operand-size resolution.

Dependencies: Depends on GAS EVEX/WIG instruction tables, vector-length-specific operand typing, compressed displacement scaling, mask decorator parsing, and correct source-size inference in both syntaxes.

Integration role: This is a high-value assembler regression file for edge conditions where mnemonic family, destination width, source width, and compressed displacement scaling interact. It likely protects against subtle encoder regressions more than parser-only issues.

Risks:
- The file is dense and repetitive; missed cases or accidental asymmetry between AT&T and Intel halves are hard to audit manually.
- Only positive assembly cases are visible; no invalid source-size/destination-size combinations are shown.
- WIG behavior is architecture-specific and easy to regress if opcode tables or EVEX disp scaling logic change.

Study notes:
- The `Disp8` comments are the key signal: they mark expected compressed-displacement boundaries derived from effective memory operand size for each form.
- Intel syntax makes source memory widths explicit, which is useful for understanding how each mnemonic maps byte/word/dword/qword inputs into widened vector lanes.
- The progression from `xmm` destination to `ymm` destination usually doubles the boundary offsets, reflecting wider effective memory footprints in the encoded form.
