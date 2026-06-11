# Research: sources/binutils-gdb/gas/testsuite/gas/i386/avx512bitalg.s

Source group: `group-000231-f4023a1a44b9`
Grouped report: `Docs/researches/groups/group-000231-f4023a1a44b9_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512bitalg.s`
- Purpose: tests 32-bit `AVX512BITALG` instruction acceptance for `vpshufbitqmb`, `vpopcntb/w`, plus visible `vpopcntd/q` coverage under the same feature comment.
- Important symbols/configuration: `.text`, label `bitalg`, `.intel_syntax noprefix`, and inline `Disp8` annotations.
- Visible dependencies: ZMM vectors, mask registers as destinations and writemasks, memory operands with large negative offsets, and limited broadcast forms for `vpopcntd/q`.
- Integration role: acts as a compact GAS regression set for BITALG-related encodings and mask-destination compare-style operations in both syntaxes.
- Risks: the inclusion of `vpopcntd/q` under `AVX512BITALG` comments can confuse feature ownership during maintenance; coverage is thinner than later BW/FP16 files, so missing variants may not be obvious.
- Study notes: `vpshufbitqmb` is the distinctive mask-producing instruction here; the rest mostly exercise byte/word popcount data-paths and a few dword/qword broadcast cases.
