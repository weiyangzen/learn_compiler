# Research: sources/bpf-next/lib/crypto/mpi/generic_mpih-sub1.c

Source group: `group-003961-bc2fe1ffc320`
Grouped report: `Docs/researches/groups/group-003961-bc2fe1ffc320_research.md`

## `sources/bpf-next/lib/crypto/mpi/generic_mpih-sub1.c`
- Purpose: limb-wise subtraction helper for equal-sized MPI arrays.
- Important symbols/config: `mpihelp_sub_n()` subtracts `s2_ptr` from `s1_ptr` into `res_ptr`, returning final borrow.
- Dependencies/integration: same GMP-style MPI helper layer as the other files.
- Risks/study notes: borrow is accumulated by first adding prior carry to the subtrahend, then checking `y > x` after the main subtract. Negative-index looping again is intentional performance style.
