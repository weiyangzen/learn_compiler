# Research: sources/binutils-gdb/sim/testsuite/bfin/c_ldst_st_p_p_pp.s

Source group: `group-000650-e294890a4f34`
Grouped report: `Docs/researches/groups/group-000650-e294890a4f34_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldst_st_p_p_pp.s`
Purpose: regression for post-increment pointer-register stores `[Pn ++] = Preg` followed by sequential loads. Important symbols: `P4` and `FP` are reset with `loadsym`, then three post-increment stores per base are checked with two rounds of `[Pn ++]` loads; untouched trailing memory is also observed through expected original values like `0x8C8D8E8F`. Integration role: verifies both store value and pointer advance for the `p++` form. Risks/study notes: only pointer-register sources are covered; the final checks intentionally depend on untouched initialized data, so this also implicitly checks that increment count matches the number of stores.
