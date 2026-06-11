# Research: sources/bpf-next/lib/crypto/mpi/mpih-mul.c

Source group: `group-003962-79330a8b2b0f`
Grouped report: `Docs/researches/groups/group-003962-79330a8b2b0f_research.md`

## `sources/bpf-next/lib/crypto/mpi/mpih-mul.c`
Purpose: limb-level multiplication and squaring backends, including Karatsuba recursion. Important symbols/config: `mul_n_basecase()`, `mul_n()`, `mpih_sqr_n_basecase()`, `mpih_sqr_n()`, `mpihelp_mul_karatsuba_case()`, `mpihelp_release_karatsuba_ctx()`, and the public `mpihelp_mul()`; recursion switches at `KARATSUBA_THRESHOLD`. Dependencies/integration: relies on add/sub/mul-by-limb helpers, temp-space management from `mpiutil.c`, and the threshold/config in `mpi-internal.h`. Risks/study notes: overlap is forbidden for destination vs inputs, and the recursion uses `prodp` and `tspace` aggressively; the Karatsuba context allocator lifecycle is essential for understanding memory behavior.
