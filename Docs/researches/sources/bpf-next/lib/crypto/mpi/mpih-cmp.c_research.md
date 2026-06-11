# Research: sources/bpf-next/lib/crypto/mpi/mpih-cmp.c

Source group: `group-003962-79330a8b2b0f`
Grouped report: `Docs/researches/groups/group-003962-79330a8b2b0f_research.md`

## `sources/bpf-next/lib/crypto/mpi/mpih-cmp.c`
Purpose: raw limb-array comparison helper for equal-size unsigned values. Important symbols: `mpihelp_cmp()` walks from most significant limb downward and returns `1/0/-1`. Dependencies/integration: used by higher-level signed compare, division estimation, and Karatsuba split comparisons. Risks/study notes: the helper requires the caller to pass the relevant `size`; the comment about avoiding subtraction is about preventing signed-overflow UB.
