## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512f.s`

Purpose: GAS i386 testsuite input that stress-tests 32-bit AT&T-syntax assembly acceptance and encoding coverage for AVX-512F instructions. The visible chunk is a large operand-matrix file, not executable program logic; `_start` is just an anchor label after `.text`.

Important symbols/configuration:
- `.text` and `_start:` are the only structural symbols visible.
- Comments such as `# AVX512F` and `# AVX512F Disp8` document intended feature class and compressed-displacement boundary cases.
- No visible `.arch`/`.cpu` directives appear in this chunk, so AVX-512F enablement is not configured inside the shown text.
- Operand forms systematically vary:
  - mask/zeroing: `{%k7}`, `{%k7}{z}`
  - rounding / exception control: `{rn-sae}`, `{ru-sae}`, `{rd-sae}`, `{rz-sae}`, `{sae}`
  - broadcast memory forms: `{1to8}`, `{1to16}`
  - immediates: mostly `$0xab` and `$123`
  - displacement boundary probes: e.g. `8128/8192`, `1016/1024`, `508/512`, and negative mirrors

Dependencies:
- Depends on GNU `gas` i386 parser/encoder understanding AVX-512F register classes (`%zmm`, `%ymm`, `%xmm`, `%k`), AT&T operand order, EVEX masking, broadcast, SAE/rounding decorators, and gather/scatter addressing forms.
- Implicitly depends on external testsuite expectations or driver flags not shown here; this file only provides assembly source.

Integration role:
- Acts as a coverage corpus for the assembler backend, especially EVEX encoding decisions in 32-bit mode.
- The instruction families covered in the visible chunk include floating-point arithmetic, comparisons, moves, converts, FMA/FMSUB/FNMADD/FNMSUB variants, gather/scatter, permutes/shuffles, broadcasts, expands/compresses, bitwise ops, shifts, min/max, and integer comparisons.
- The repeated “normal / masked / masked-zero / memory / broadcast / Disp8 boundary” pattern suggests the file is designed to catch parser or encoder regressions across operand forms rather than validate runtime behavior.

Risks:
- This is highly manual and repetitive, so maintenance risk is omission or inconsistent variant coverage when instructions are added or syntax rules change.
- Comments like `Disp8` are informative only; the actual pass/fail oracle is elsewhere, so mismatches between comment intent and encoded output would not be visible from this file alone.
- Duplicate-looking cases appear in gather/scatter blocks; they may be intentional redundancy, but they also make accidental duplication hard to distinguish from purposeful coverage.
- The chunk is partial and ends mid-instruction (`vpsravq ... -1024(%edx){1to8}, %`), so visible coverage is incomplete.

Study notes:
- The most valuable pattern is the boundary selection: each instruction often tests exactly-on-Disp8-scale and just-outside values to exercise compressed displacement encoding.
- Scalar forms (`sd`/`ss`) are tested separately from packed vector forms, with mask requirements preserved where AVX-512F defines them.
- Named compare mnemonics (`vcmpeq_oqpd`, `vcmptrueps`, etc.) and immediate-form compares (`vcmppd`, `vpcmpd`, `vpcmpq`) are both covered, which is useful for studying GAS mnemonic alias handling.
- Gather/scatter cases are especially relevant for 32-bit mode because they combine legacy addressing bases with AVX-512 index vector registers.
