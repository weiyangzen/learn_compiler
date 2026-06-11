# Research: sources/binutils-gdb/sim/testsuite/bfin/c_logi2op_alshft_mix.s

Source group: `group-000651-4d43c470ee5b`
Grouped report: `Docs/researches/groups/group-000651-4d43c470ee5b_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_logi2op_alshft_mix.s`
Mixed regression for arithmetic right shift `>>>=`, logical right shift `>>=`, and left shift `<<=` on positive and negative operands. The file’s value is breadth: it checks sign propagation, zero fill, and overflow-to-zero style cases in one place. Study note: several inline comments are stale or misleading; trust the `CHECKREG` expectations, not the prose comments.
