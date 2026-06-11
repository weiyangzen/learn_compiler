# Research: sources/bpf-next/lib/raid6/recov_rvv.c

Source group: `group-003980-9c5de18ae23e`
Grouped report: `Docs/researches/groups/group-003980-9c5de18ae23e_research.md`

## `sources/bpf-next/lib/raid6/recov_rvv.c`
- RISC-V vector recovery backend using RVV gather/shuffle operations over 16-byte chunks to implement both two-data and data+P recovery.
- Important symbols are the internal helpers `__raid6_2data_recov_rvv()` / `__raid6_datap_recov_rvv()`, `kernel_vector_begin/end`, and `raid6_recov_rvv`. Risk: the code hard-sets `vsetvli` for 16 bytes and relies on RVV gather semantics plus precomputed `raid6_vgfmul` layout.
