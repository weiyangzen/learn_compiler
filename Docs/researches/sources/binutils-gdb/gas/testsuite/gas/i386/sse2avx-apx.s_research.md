# Research: sources/binutils-gdb/gas/testsuite/gas/i386/sse2avx-apx.s

Source group: `group-000239-2cbb83cb6684`
Grouped report: `Docs/researches/groups/group-000239-2cbb83cb6684_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/sse2avx-apx.s`
Massive `.sse_check warning` matrix using APX EGPR memory operands (e.g. `%r16`) with SSE2/SSE3/SSE4/GFNI/AES-style legacy mnemonics that should promote to AVX; role is integration between APX extended GPRs and SSE-to-AVX conversion; risk is incorrect template selection when legacy encodings cannot address EGPRs.
