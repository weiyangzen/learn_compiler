# Research: sources/binutils-gdb/sim/testsuite/bfin/testset2.s

Source group: `group-000659-6171a4387557`
Grouped report: `Docs/researches/groups/group-000659-6171a4387557_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/testset2.s`
Smaller `TESTSET` regression that uses a single word at `datalabel` to verify first acquisition sets `CC=1` and byte `0x80`, while a second acquisition leaves `CC=0` with the byte still set. It complements `testset.s` by providing a readable lock-semantics sanity case with fewer cache/system details.
