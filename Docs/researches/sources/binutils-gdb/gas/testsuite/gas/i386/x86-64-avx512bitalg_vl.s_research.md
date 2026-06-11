# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512bitalg_vl.s

Source group: `group-000242-5b5c5e6f853f`
Grouped report: `Docs/researches/groups/group-000242-5b5c5e6f853f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512bitalg_vl.s`
- Purpose: VL companion test for `AVX512BITALG`, validating `xmm` and `ymm` forms omitted from the full-width file.
- Important symbols/config: `_start`, `.text`, `.intel_syntax noprefix`; comments explicitly tag `AVX512{BITALG,VL}`.
- Coverage focus: `vpshufbitqmb` with mask-register destinations for both 128-bit and 256-bit vectors, plus `vpopcntb/w/d/q` across `xmm` and `ymm`.
- Encoding cases under test: masked and zero-masked destination vectors, indexed memory, disp8 boundaries sized to VL widths (`2032` for `xmm`, `4064` for `ymm`), and broadcast forms for `vpopcntd/q` with width-appropriate element replication counts.
- Dependencies/integration: validates that GAS feature gating and EVEX width selection work when `BITALG` is combined with `VL`.
- Risks: no `zmm` cases here by design, so diagnosing a failure may require reading this file together with the non-VL BITALG file to see whether the bug is width-specific or mnemonic-specific.
- Study notes: this file is a clean reference for how the same mnemonic family expands across VL widths while preserving mirrored AT&T and Intel syntax coverage.
