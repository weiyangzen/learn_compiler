# Research: sources/binutils-gdb/gold/testsuite/weak_undef_file2.cc

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/weak_undef_file2.cc`
- Purpose: alternate shared library that does define the weak-undefined symbol target `no_such_symbol_` but lacks `link_time_only`.
- Symbols/config: `is_such_symbol_ = 1`, `no_such_symbol_ = 2`, weak `v2`, `v3 = &v2`, tests `t1/t2/t3`. Integration: runtime-loaded substitute in weak-undef tests. Risk/study: comparison against file1 distinguishes link-time vs runtime binding.
