# Research: sources/binutils-gdb/gas/testsuite/gas/mips/msa-relax.s

Source group: `group-000260-d22f7752e16f`
Grouped report: `Docs/researches/groups/group-000260-d22f7752e16f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/msa-relax.s`
MSA relaxation-range test: forward branches from `foo` to `bar`, then back across a `0x20000` byte gap. It validates long-range handling for all `bz.*`/`bnz.*` element-size variants.
