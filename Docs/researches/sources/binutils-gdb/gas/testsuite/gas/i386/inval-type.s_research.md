# Research: sources/binutils-gdb/gas/testsuite/gas/i386/inval-type.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/inval-type.s`
Purpose: negative operand-type test that should yield type mismatches, not size mismatches. Important symbols/config: bad combos for `blendvps`, `bsf`, `bswap`, `fcomi`, `inl`, `movntdqa`, `movntdq`; integration role: diagnostic-quality regression input; risks/study notes: comments make clear that exact error class matters.
