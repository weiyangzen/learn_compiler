# Research: sources/binutils-gdb/gas/testsuite/gas/i386/avx512bw.s

Source group: `group-000231-f4023a1a44b9`
Grouped report: `Docs/researches/groups/group-000231-f4023a1a44b9_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512bw.s`
- Purpose: the main 32-bit AVX512BW assembler coverage file, broader than `-wig`, spanning arithmetic, packs, broadcasts, compares, mask-register ops, moves, permutes, tests, and conversion stores/loads.
- Important symbols/configuration: `.text`, `_start`, `.intel_syntax noprefix`; comments annotate `AVX512BW`, some combined `AVX512{BW,VL}` aliases, mask behavior, broadcasts, and disp8 boundaries.
- Visible dependencies: ZMM/YMM/XMM vectors, k-register ALU and move instructions (`kand*`, `kmov*`, `kshift*`, `kadd*`, `kunpck*`), GPRs for `kmovd` and `vpbroadcast[b/w]`, masked vector stores, scalar/memory broadcasts, compare immediates, and dense 32-bit addressing edge cases.
- Integration role: this is a central GAS i386 regression asset for AVX512BW parsing and encoding, covering both vector instructions and related mask-register instruction subsets in one source file.
- Risks: very large manual matrix with mixed concerns; feature overlap with `avx512bw-wig.s` and `avx512bw-opts.s` means future edits can duplicate or diverge subtly; alias mnemonics like `vpcmpleb`/`vpcmpneqw` raise the chance of parser regressions if canonicalization changes.
- Study notes: split mentally into subdomains: BW vector ALU, broadcasts and narrowing stores, mask-register scalar ops, and compare/test alias mnemonics. The file is most useful as a catalog of accepted operand shapes and alias spellings.
