# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-sse2avx.s

Source group: `group-000250-3bb2b6c20e2c`
Grouped report: `Docs/researches/groups/group-000250-3bb2b6c20e2c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-sse2avx.s`
Massive i386 GAS test input for 64-bit SSE-to-AVX instruction rewriting/acceptance, split by operand shape comments (`mem64`, `xmm/mem128`, `imm8`, REX-prefix conversions) and mirrored in both AT&T and Intel syntax via `.intel_syntax noprefix`. Important symbols are just `_start` and many instruction forms, including `{rex}`, `{load}`, `{store}`, `{evex}`, `{vex3}` decorators and high register cases (`%xmm14`, `%r16d`); integration is as a parser/encoder regression matrix for legacy SSE, AVX-encoded aliases, and prefix handling. Main risk is brittleness: the file is exhaustive but hand-maintained, so small parser rule changes can cause broad churn, and it validates accepted spellings/encodings rather than runtime behavior.
