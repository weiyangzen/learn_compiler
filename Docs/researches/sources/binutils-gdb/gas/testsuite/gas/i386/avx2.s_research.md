# Research: sources/binutils-gdb/gas/testsuite/gas/i386/avx2.s

Source group: `group-000229-fcf3b9187933`
Grouped report: `Docs/researches/groups/group-000229-fcf3b9187933_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx2.s`
Purpose: broad AVX2 coverage for both syntaxes. Important config/symbols: tests `vpmaskmov*`, `vpermpd/q`, `vpermd/ps`, variable shifts, `vbroadcast*`, `vinserti128`/`vextracti128`, and `vmovntdqa`; switches to `.intel_syntax noprefix` midway. Dependencies/integration: validates operand order rewriting, memory-size inference, and broadcast/register source rules for core AVX2. Risks/study notes: comments are operand-shape oriented, which makes this a good parser study file.
