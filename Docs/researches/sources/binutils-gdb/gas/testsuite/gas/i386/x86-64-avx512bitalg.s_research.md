# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512bitalg.s

Source group: `group-000242-5b5c5e6f853f`
Grouped report: `Docs/researches/groups/group-000242-5b5c5e6f853f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512bitalg.s`
- Purpose: acceptance test for 64-bit `AVX512BITALG` instructions, centered on `vpshufbitqmb` plus byte/word/dword/qword popcount mnemonics.
- Important symbols/config: `_start`, `.text`, `.intel_syntax noprefix`; comments distinguish plain feature checks from `Disp8` cases.
- Coverage focus: `vpshufbitqmb` writes a mask register result (`%k5`/`k5`) from `zmm` inputs, while `vpopcntb/w/d/q` check vector outputs with optional masking and a small set of memory forms.
- Encoding cases under test: full-width `zmm` only, masked and masked-zero forms where supported, and a few memory operands including indexed addressing plus broadcast/disp8 examples for `vpopcntd/q`.
- Dependencies/integration: depends on GAS opcode tables correctly separating BITALG from VPOPCNTDQ semantics and on mask-register destination parsing for `vpshufbitqmb`.
- Risks: coverage is intentionally thinner than the FP16 file; there are only spot checks per mnemonic, so regressions in rarer addressing combinations could escape this file alone.
- Study notes: the interesting distinction is that `vpopcntd/q` appear here under `AVX512BITALG`, while another file tests `AVX512_VPOPCNTDQ`; this subset is about accepted encodings in a BITALG context, not semantic exclusivity.
